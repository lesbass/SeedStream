# Containerizing SeedStream for CI/CT Pipelines — Ideas & Discussion Draft

**Status:** Draft for discussion. Nothing here is built yet — this is a menu of
options and a recommendation so we can argue about the shape before writing a
`Dockerfile`.

**Author:** initial brain-dump, June 2026.

---

## 1. What SeedStream actually is (and why that shapes the container)

SeedStream is a **stateless, batch, run-to-completion CLI**. You give it a job
YAML, it generates N records to a destination, then exits. It is *not* a daemon,
not a server, has no listening port, holds no state between runs.

That single fact drives every container decision:

- **One-shot container, not a long-running service.** The right primitives are
  `docker run --rm`, a Kubernetes **`Job`** (not a `Deployment`), a GitLab/GitHub
  CI job step, an Argo Workflow step. Exit code 0 = success, non-zero = fail the
  pipeline.
- **Inputs are config + (optional) seed; outputs go to a destination.** The
  container's job is to wire those four things — config in, seed in, secrets in,
  records out — and nothing else.
- **Deterministic by design.** Same seed → same records. This is gold for CI:
  the data a test sees is reproducible and pinnable. The container should make
  the seed an explicit, first-class input (see §6).

The CLI verbs we containerize: `execute` (the main one), `validate` (dry-run a
job — perfect for a CI "config lint" stage), `inspect` (DDL → structure YAML),
`encrypt` (secret handling helper).

---

## 2. The four things to get in/out of the container

| Concern | Direction | What it is | Proposed mount/mechanism |
|--|--|--|--|
| **Structure + job config** | in (read-only) | `config/structures/*.yaml`, `config/jobs/*.yaml` | bind-mount / `ConfigMap` at `/work/config`, RO |
| **Seed** | in (read-only) | embedded / file / env / remote | env var or secret file (see §6) |
| **Secrets** | in (read-only) | DB creds, Kafka SASL, remote-seed bearer token | env from secret store, never baked in image |
| **Output (file destination)** | out (read-write) | generated JSON/CSV/Protobuf | bind-mount / `emptyDir` / PVC at `/work/out`, RW |
| **JDBC driver** | in (read-only) | not bundled by design (`extras/`) | image layer *or* mounted volume (see §5) |

Everything else (Kafka broker, Postgres) is a **network dependency**, not a
mount — reached over the container network (see §7).

### Proposed canonical layout inside the container

```
/work
├── config/          # RO  — structures/ + jobs/   (mount or ConfigMap)
│   ├── structures/
│   └── jobs/
├── seed/            # RO  — optional seed file     (secret/volume)
├── out/             # RW  — file-destination output (volume/PVC/emptyDir)
└── extras/          # RO  — JDBC drivers if DB dest (layer or volume)
```

`WORKDIR /work`. The CLI is on `PATH` (or `ENTRYPOINT`). A run is then just:

```bash
docker run --rm \
  -v "$PWD/config:/work/config:ro" \
  -v "$PWD/out:/work/out" \
  seedstream:latest \
  execute --job config/jobs/kafka_address.yaml --count 100000 --seed 42
```

Open question for discussion: do we want `structures_path` to default to
`/work/config/structures` inside the image so job files stay portable between
laptop and container? (Job YAML already supports `structures_path`; we'd just
set a container-friendly default.)

---

## 3. Image strategy — three viable builds

### Option A — `installDist` + JRE base (recommended starting point)
Gradle `:cli:installDist` already produces `bin/cli` + `lib/*.jar` + the
`extras/` classpath dir. Copy that tree into a JRE image.

- ✅ Mirrors exactly how we run the CLI today and in the e2e benchmark script.
- ✅ `extras/` is already on the classpath → JDBC drivers drop in cleanly.
- ✅ Layer-friendly: deps change rarely (cache the `lib/` layer), app code often.
- ➖ Multi-file layout (vs one jar).

### Option B — `fatJar` + JRE base
We already have a `fatJar` task (`seedstream-<version>.jar`, Main-Class set).

- ✅ Single artifact, dead simple `java -jar`.
- ➖ JDBC drivers are **not** in the fat jar (by design) → must append a driver
  dir to the classpath manually (`java -cp "seedstream.jar:/work/extras/*" ...`),
  which is clumsier than Option A's `extras/`.
- ➖ Kafka client *is* bundled (runtimeOnly), so jar is chunky.

### Option C — distroless / native
`gcr.io/distroless/java21` for a minimal attack surface, or a GraalVM native
image for sub-second startup and tiny footprint.

- ✅ Smallest, most secure (distroless: no shell, no package manager).
- ➖ Distroless has no shell → harder to debug; entrypoint must be exact.
- ➖ Native image is a real project (reflection config for Datafaker/Jackson,
  Picocli has good native support but Datafaker is reflection-heavy). Park it as
  a "phase 2" optimization, not the first cut.

**Recommendation:** Start with **Option A on `eclipse-temurin:21-jre`** (or
`-jre-alpine` if glibc/Datafaker locales behave — needs testing), multi-stage so
the build JDK never ships. Revisit distroless once it works; keep native on the
backlog.

### Sketch — multi-stage, Option A

```dockerfile
# ---- build stage ----
FROM eclipse-temurin:21-jdk AS build
WORKDIR /src
COPY . .
RUN ./gradlew :cli:installDist --no-daemon

# ---- runtime stage ----
FROM eclipse-temurin:21-jre
WORKDIR /work
COPY --from=build /src/cli/build/install/cli /opt/seedstream
# JDBC drivers: bake in here OR mount at runtime (see §5)
ENV PATH="/opt/seedstream/bin:${PATH}"
# Run as non-root; only /work/out needs to be writable
RUN useradd -r -u 10001 seed && mkdir -p /work/out && chown -R seed /work
USER seed
ENTRYPOINT ["cli"]
CMD ["--help"]
```

`ENTRYPOINT ["cli"]` + args-as-`CMD` means the run reads naturally:
`docker run seedstream:tag execute --job ... --count ...`.

---

## 4. Mapping container resources → SeedStream knobs (the interesting part)

This is where SeedStream's two performance levers — **`--threads`** and **JVM
heap** — must be tied to the container's **CPU** and **memory** limits, or you
get either OOM kills or idle cores.

### Memory limit → heap
Java 21 is **container-aware** (`UseContainerSupport` on by default): the JVM
reads the cgroup memory limit, not the host's. So **prefer percentage-based heap
over a fixed `-Xmx`**, so the same image adapts to whatever limit the pipeline
sets:

```
JAVA_OPTS="-XX:MaxRAMPercentage=75.0 -XX:InitialRAMPercentage=50.0"
```

From the June 2026 e2e baseline, SeedStream is remarkably heap-light: heap
**stays 18–78 MB** across file/Kafka/DB at 100k records, GC < 5%. So the floor is
low — a **256Mi** limit already ran every scenario successfully. Memory is *not*
the scaling lever here; throughput barely moves between 256Mi and 1Gi. **Give it
256–512Mi and move on.** (Caveat: heap need grows with very large nested arrays
or huge batch sizes — size from the workload, not blindly.)

### CPU limit → `--threads`
This is the lever that matters, but **only for some destinations**:

- **File**: ~overhead/IO-bound at a ceiling (~33–39k rec/s on the baseline box);
  thread count barely moves it. 1–4 threads is plenty.
- **Kafka**: scales with threads (nested-record serialization is the work):
  ~22k→~31k going 1→4 threads. Worth giving it cores.
- **Database (JDBC)**: bottleneck is the single write path — **more threads do
  *not* help** (~530–676 rec/s regardless). Don't waste CPU requests on it.

So the recommendation is **don't hardcode `--threads`**; derive it. Either:
1. Let the CLI default to available processors (it reads the cgroup CPU quota via
   `Runtime.availableProcessors()`, which is container-aware in Java 21), **or**
2. Pass `--threads` explicitly from the orchestrator to match the CPU limit, and
   document the per-destination guidance above.

**Resolved (see Decision 2):** auto-size — threads default to the cgroup-visible
CPU count (container-aware in Java 21) and heap to `MaxRAMPercentage`, so the dev
tunes throughput by sizing the container, not by passing flags. `--threads`
stays available as a manual override; no per-destination magic in the entrypoint.

### A starting recommendation table (from the baseline run)

| Destination | CPU request | Mem limit | `--threads` | Why |
|--|--|--|--|--|
| file | 1–2 cores | 256–512Mi | 1–4 | IO/overhead-bound ceiling |
| kafka | 4 cores | 256–512Mi | 4 | serialization scales with cores |
| database | 1 core | 256Mi | 1–4 (no gain) | single JDBC write path |

These numbers are **for the baseline machine** (AMD Ryzen 5 PRO 4650U, 2.1 GHz);
a faster CPU shifts them. The point is the *shape*, not the absolutes.

---

## 5. JDBC drivers — the one real wrinkle

By deliberate design the CLI does **not** bundle JDBC drivers; they go in
`extras/` on the classpath. (We just hit this in the e2e runner — `installDist`
wipes `extras/`, so the driver has to be re-placed each build.) In a container we
have three options:

1. **Bake the driver into the image** at build time (`COPY postgresql-*.jar
   /opt/seedstream/extras/`). Simple, self-contained, but couples the image to a
   DB vendor/version and re-bloats it. Maybe build **flavored images**
   (`seedstream:pg`, `seedstream:mysql`) or a `seedstream:jdbc-all`.
2. **Mount the driver at runtime** into `/work/extras` (volume / initContainer
   that downloads it). Keeps the base image vendor-neutral; the pipeline supplies
   the driver it needs. Matches the "drivers are the user's responsibility" design
   philosophy.
3. **Build-arg driver list** — a `--build-arg JDBC=postgresql:42.7.11` that pulls
   the jar during build. Middle ground.

**Recommendation:** vendor-neutral base image (no driver) + **mount at runtime**
for DB jobs, and *optionally* publish a couple of convenience flavored tags for
the common databases. This stays true to the existing design and keeps file/Kafka
images tiny (no DB driver they'll never use).

---

## 6. Seeds in CI — making determinism a first-class input

Seed resolution today: CLI `--seed` > job YAML > default 0. Seed *types*:
`embedded`, `file`, `env`, `remote`. For pipelines:

- **`env` seed** is the natural CI fit — inject `SEED` as an environment variable
  (from a pipeline variable / matrix axis). Same seed across a PR's runs = stable
  golden data; bump the seed to regenerate fixtures deliberately.
- **`file` seed** → mount a seed file at `/work/seed/...` (e.g. a committed
  fixture seed, or one produced by an earlier pipeline stage).
- **`remote` seed** (bearer/basic/api_key) → the token is a **secret**, injected
  by env from the secret store, *never* in the image or the job YAML. The
  `encrypt` subcommand may help here — worth a section once we design it.
- **CI matrix idea:** seed as a matrix axis (`seed: [1, 2, 3]`) to generate
  several independent-but-reproducible datasets in parallel jobs.

Discussion point: should the container **echo the resolved seed** to stdout/logs
on every run (it partly does in verbose mode) so CI artifacts record exactly which
seed produced which data? I think yes — reproducibility you can't see is useless.

---

## 7. Destination networking & the "what does CI actually use this for" question

Two distinct CI/CT use cases, and they want different wiring:

### Use case A — seed a real dependency before integration tests
Pipeline spins up Kafka/Postgres (service containers / `docker-compose` /
sidecar), runs SeedStream to **populate** them, then runs the app's integration
tests against pre-seeded data.

- Kafka/DB reached over the CI network — `bootstrap.servers=kafka:9092`,
  `jdbc:postgresql://postgres:5432/...` (service hostnames, not `localhost`).
- SeedStream container `depends_on` / waits for the dependency to be ready
  (healthcheck or a wait-for-it; the e2e runner already does a `pg_isready` loop
  we can lift).
- This is the **"CT" (continuous testing)** story: fresh, deterministic data
  every test run.

### Use case B — produce fixture files as build artifacts
SeedStream writes JSON/CSV to `/work/out`, the pipeline uploads that dir as an
**artifact** / pushes to object storage. Downstream jobs (or other teams) consume
the fixtures. No broker/DB needed — file destination only, tiniest image.

### Use case C — the config-lint stage (NICE TO HAVE, not core)
`cli validate --job ...` as a pre-flight gate that fails the PR on a malformed
structure/job YAML. Near-zero resources (~1s JVM start + parse).

**Verdict: nice to have, low priority.** In a pipeline that runs `execute`
anyway, `validate` is largely **redundant** — `execute` already fails on bad
config, so the few seconds saved don't justify a dedicated stage. It only earns
its place in one narrow scenario: PRs that touch **only `config/`** (no
generation step in that pipeline), where it gives a fast standalone signal. Worth
a cheap recipe in the docs eventually; not worth dedicated implementation effort
now.

---

## 8. `docker-compose` sketch (local CT / use case A)

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment: { POSTGRES_DB: testdb, POSTGRES_USER: t, POSTGRES_PASSWORD: t }
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U t"]
      interval: 2s
      retries: 20

  seed-db:
    image: seedstream:latest
    depends_on: { postgres: { condition: service_healthy } }
    environment:
      JAVA_OPTS: "-XX:MaxRAMPercentage=75.0"
      SEED: "42"
    volumes:
      - ./config:/work/config:ro
      - ./drivers:/work/extras:ro     # postgres jdbc jar lives here
    command: >
      execute --job config/jobs/db_invoice.yaml --count 100000 --threads 4
    deploy:
      resources:
        limits: { cpus: "4", memory: 512M }
```

The `seed-db` service is one-shot: it runs, populates Postgres, exits 0, and the
test job that `depends_on` it (`condition: service_completed_successfully`) then
runs against seeded data.

---

## 9. Kubernetes `Job` sketch (use case A at scale)

```yaml
apiVersion: batch/v1
kind: Job
metadata: { name: seed-test-data }
spec:
  backoffLimit: 1            # CI should fail fast, not retry forever
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: seedstream
          image: registry/seedstream:1.x
          args: ["execute", "--job", "config/jobs/kafka_invoice.yaml",
                 "--count", "1000000", "--threads", "4"]
          env:
            - { name: JAVA_OPTS, value: "-XX:MaxRAMPercentage=75.0" }
            - name: SEED
              valueFrom: { configMapKeyRef: { name: seed-cfg, key: seed } }
            - name: KAFKA_SASL_PASSWORD
              valueFrom: { secretKeyRef: { name: kafka-creds, key: password } }
          resources:
            requests: { cpu: "4", memory: "256Mi" }
            limits:   { cpu: "4", memory: "512Mi" }
          volumeMounts:
            - { name: config, mountPath: /work/config, readOnly: true }
            - { name: out,    mountPath: /work/out }
      volumes:
        - { name: config, configMap: { name: seedstream-jobs } }
        - { name: out,    emptyDir: {} }
```

Note `requests.cpu == limits.cpu == 4` so `--threads 4` actually gets the cores
(no CFS throttling surprises). Config as a `ConfigMap`; secrets as `Secret`; file
output to `emptyDir` (or a PVC if it must outlive the Job).

---

## 10. GitHub Actions sketch (use case C + B)

```yaml
jobs:
  validate-configs:           # cheap gate on every PR
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker run --rm -v "$PWD/config:/work/config:ro" \
               ghcr.io/mferretti/seedstream:latest \
               validate --job config/jobs/file_invoice.yaml

  generate-fixtures:          # produce + upload artifacts
    needs: validate-configs
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          mkdir out
          docker run --rm \
            -e SEED=${{ github.run_number }} \
            -v "$PWD/config:/work/config:ro" -v "$PWD/out:/work/out" \
            ghcr.io/mferretti/seedstream:latest \
            execute --job config/jobs/file_invoice.yaml --count 50000 --format csv
      - uses: actions/upload-artifact@v4
        with: { name: fixtures, path: out/ }
```

(We could publish the image from this same repo via a `release` workflow +
GHCR. Out of scope for this draft, but easy.)

---

## 11. Operational details worth nailing down

- **Exit codes:** confirm the CLI returns non-zero on *any* failure (bad config,
  destination unreachable, generation error) so pipelines fail correctly. Picocli
  makes this easy; verify `validate`/`execute` both do it.
- **Logs:** structured/JSON logs to stdout (Logback is already in the CLI) so CI
  log collectors parse them. Quiet by default, `--verbose` opt-in.
- **Non-root + read-only root FS:** run as UID 10001, `readOnlyRootFilesystem:
  true`, only `/work/out` writable. Good security posture for a tool that may run
  untrusted-ish configs.
- **Image tags:** pin to a released version in CI (`:1.4.2`), never `:latest`, so
  pipelines are reproducible. Multi-arch (amd64 + arm64) via buildx for the
  Apple-silicon laptops.
- **Healthcheck/readiness:** N/A — it's a Job, not a service. Don't add one.
- **`.dockerignore`:** exclude `build/`, `.git/`, `benchmarks/build/`,
  `graphify-out/` to keep build context small.
- **Startup time:** JVM cold start ~0.5–1s; negligible next to a 100k-record run,
  but relevant for the tiny `validate` gate. (Native image would help *there*
  specifically — another argument for parking native as a targeted phase 2.)

---

## 12. Proposed phasing

1. **Phase 1 (MVP):** Multi-stage Dockerfile (Option A), vendor-neutral, non-root,
   `ENTRYPOINT cli`. Document the `/work` mount layout and the resource→threads
   mapping. Ship file + Kafka use cases. JDBC driver mounted at runtime.
2. **Phase 2:** Publish to GHCR via release workflow (multi-arch). Add a
   docker-compose for local CT. Convenience flavored tags for common JDBC
   drivers. *(Nice-to-have: a `validate` config-lint recipe for config-only PRs —
   low priority, see use case C.)*
3. **Phase 3 (optimization):** Evaluate distroless base; spike a GraalVM native
   image for the `validate` fast-path. Benchmark container startup + throughput
   vs the bare-metal baseline to confirm no regression.

---

## Decisions (resolved 2026-06-15)

The original open questions, now answered — these are the constraints the
Phase-1 implementation should follow.

1. **`structures_path` default → YES.** The image defaults `structures_path` to
   `/work/config/structures` so job YAML stays portable between laptop and
   container without per-environment edits.
2. **Threads + memory → auto-size from the container; dev tunes by sizing the
   container.** The container adapts to whatever CPU/memory limits it's given:
   - **threads** default to the cgroup-visible CPU count
     (`Runtime.availableProcessors()` is container-aware in Java 21 — reads the
     CFS quota), so no `--threads` flag is needed in normal use;
   - **heap** scales via `-XX:MaxRAMPercentage` against the cgroup memory limit.

   The tested developer does **not** pass tuning flags — they just **size the
   container** (give it more cores/RAM) when they want more speed/throughput, and
   the app uses what's there. `--threads` remains available as a manual override.
   *(Revisit only if/when we build multi-job orchestration — then the
   orchestrator owns sizing.)*
3. **JDBC → vendor-neutral base for the MVP.** Base image bundles **no** driver;
   DB jobs mount the driver into `/work/extras`. Flavored convenience tags
   (`:pg`, …) are explicitly out of MVP scope (possible later, see Phase 2).
4. **User-facing doc → YES to all.** Ship an ops guide at `docs/CONTAINER.md`
   and link it from both `README.md` and `benchmarks/README.md`.
5. **Distribution → both.** Primary quick path: **publish images to GHCR** so
   people just `docker pull` and run (testing/eval phase). A second,
   optimized build stage (smaller/distroless, possibly native) comes *if ever* —
   not required for MVP. Local `docker build` stays supported throughout.
6. **Primary story → use case A (seed → test → destroy).** The core value of
   this repo in CI is: **spin up the DB/Kafka, generate the _same_ deterministic
   data every time, run tests against it, tear it down** — which also cuts DB
   cost (ephemeral, no standing fixtures). Use case B (fixture artifacts) is a
   **side consequence** and may be skipped entirely; a common variant of A is the
   CI spinning up an **endpoint** and SeedStream pushing data to it instead of a
   database. Design and docs lead with A.

## Future enhancements (out of scope here — parked)

- **Record-the-seed primitive.** Idea raised 2026-06-15: a new primitive field
  type `seed` that *emits* the seed that produced the record (and a companion for
  the RNG state) so each generated record self-documents exactly what produced
  it — full reproducibility down to the row. This is a generator/type-system
  feature, tracked separately from containerization; noted here only so it isn't
  lost. (Supersedes the earlier "echo the resolved seed to logs" half-measure.)
