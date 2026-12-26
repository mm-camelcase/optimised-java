<h1 align="center">Java Optimised</h1>

<p align="center">
  <strong>Five builds of one small Spring Boot service, and what was measured for each.</strong><br>
  A Spring Boot 3.3 / Java 17 CRUD service, built five ways: from a single-stage JDK image to a GraalVM native image.
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-orange?logo=openjdk&logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

<p align="center">
  <a href="#run-it">Run it</a> ·
  <a href="#results">Results</a> ·
  <a href="#the-variants">The variants</a> ·
  <a href="#limits">Limits</a> ·
  <a href="AGENTS.md">For agents</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/overview-dark.svg">
    <img src="docs/readme/overview-light.svg" width="560" alt="Diagram: One small service, user-service, on Spring Boot 3.3 and Java 17, is built five ways, one branch each. The compressed image sizes are: v0.5, single stage with a full JDK, 273.1 MB; v1, multi-stage with a Zulu JDK 17 runtime, 239.2 MB; v2, multi-stage with a distroless Java 17 runtime, 135.3 MB; v3, the same Dockerfile as v2 with CI caching, 145.6 MB; v4, a GraalVM native image on ubuntu:22.04, 122.9 MB. Three things were measured: image size for all five from the Docker Hub API, startup for v2 and v4 as the median of 5 runs, and memory and CPU for v4 and one JVM run with psrecord under a light load. The raw samples, log lines and graphs are in the results folder of this repository.">
  </picture>
</p>

**Status:** results, the load script and the method. The Java code, Dockerfiles and CI workflows are not in this repository: each variant is a branch of [`mm-camelcase/user-service`](https://github.com/mm-camelcase/user-service). Some figures were not measured, and v0.5 and v4 no longer build from source. See [Limits](#limits).

**Stack:** Docker, Bash and `psrecord`. The service measured is Spring Boot 3.3 on Java 17, with a GraalVM native build.

The compressed image went from 273.1 MB to 122.9 MB, and the native build started in 0.43 s against 8.70 s for the distroless JVM build and used about 40% less memory than a JVM run under the same light load.

## What it shows

- **Startup, measured.** The native build (v4) started in 0.43 s against 8.70 s for the distroless JVM build (v2). Each figure is the median of 5 runs. The log lines are in [`results/startup-v2.txt`](results/startup-v2.txt) and [`results/startup-v4.txt`](results/startup-v4.txt).
- **Memory and CPU, with the raw samples.** Under the same light load, real memory for the native build was 39% lower at peak and 40% lower on average than for a JVM run. The samples are in [`results/standard.txt`](results/standard.txt) and [`results/native.txt`](results/native.txt).
- **A load you can replay.** [`scripts/load-test.sh`](scripts/load-test.sh) sends a couple of hundred `curl` requests with pauses between them. [`tools/psrecord/README.md`](tools/psrecord/README.md) shows how to record the process while it runs.

## Run it

You need Docker, `git`, `curl` and Python with [`psrecord`](tools/psrecord/README.md). Port 8080 must be free. Remove the old `user-service` container before starting another.

The quickest way is to run a published image:

```sh
docker run -d --name user-service -p 8080:8080 camelcasemm/user-service:optomised-v4
docker logs user-service | grep "Started UserApplication"
```

Change the tag to run another variant.

<details>
<summary><strong>Build a variant from source (shown for v2)</strong></summary>

```sh
git clone https://github.com/mm-camelcase/user-service.git
cd user-service
git checkout optomised-v2
docker build -t user-service:v2 .
docker run -d --name user-service -p 8080:8080 user-service:v2
```

Not every variant builds today. See [Limits](#limits).

</details>

Then measure. In one terminal, find the process ID and start `psrecord`:

```sh
docker top user-service            # note the PID
psrecord <PID> --log native.txt --plot native.png --interval 1
```

In a second terminal, run the load script from this repository:

```sh
git clone https://github.com/mm-camelcase/optimised-java.git
cd optimised-java
bash scripts/load-test.sh
```

Stop `psrecord` with Ctrl-C when the script finishes. `psrecord` needs to see the process, so run it on the Docker host. With Docker Desktop on macOS or Windows, containers run inside its own virtual machine and the PID is not visible from your shell.

## Results

Image size, for each variant:

| Variant (branch) | What it does | Image, compressed (MB) |
| --- | --- | --- |
| [`optomised-v0.5`](https://github.com/mm-camelcase/user-service/tree/optomised-v0.5) | Single stage, full JDK | 273.1 |
| [`optomised-v1`](https://github.com/mm-camelcase/user-service/tree/optomised-v1) | Multi-stage, Zulu JDK 17 runtime | 239.2 |
| [`optomised-v2`](https://github.com/mm-camelcase/user-service/tree/optomised-v2) | Multi-stage, distroless Java 17 runtime | 135.3 |
| [`optomised-v3`](https://github.com/mm-camelcase/user-service/tree/optomised-v3) | Same Dockerfile as v2, adds CI caching | 145.6 |
| [`optomised-v4`](https://github.com/mm-camelcase/user-service/tree/optomised-v4) | GraalVM native image on `ubuntu:22.04` | 122.9 |
| JVM run (variant not recorded) | Baseline for memory and CPU | not recorded |

Startup, memory and CPU, for the same variants:

| Variant | Startup, median (s) | Real memory, max / avg (MB) | CPU, max / avg (%) |
| --- | --- | --- | --- |
| v0.5 | not measured | not measured | not measured |
| v1 | not measured | not measured | not measured |
| v2 | 8.70 | not measured | not measured |
| v3 | not measured | not measured | not measured |
| v4 | 0.43 | 214.2 / 204.0 | 7.0 / 1.6 |
| JVM run (variant not recorded) | not recorded | 348.4 / 341.9 | 159.7 / 19.6 |

The branch names are spelt `optomised`. That is how they exist in `user-service`.

How each column was measured:

- **Image size:** compressed size of the `linux/amd64` image for the matching tag of [`camelcasemm/user-service`](https://hub.docker.com/r/camelcasemm/user-service/tags) on Docker Hub, read from the Docker Hub API on 24 December 2026. 1 MB is 1,000,000 bytes.
- **Startup:** the time in Spring Boot's `Started UserApplication in X seconds` log line, default profile (in-memory H2). Median of 5 runs of the published image, measured on 24 December 2026. Log lines and machine details are in [`results/startup-v2.txt`](results/startup-v2.txt) and [`results/startup-v4.txt`](results/startup-v4.txt).
- **Memory and CPU:** `psrecord` sampling the application process once a second while [`scripts/load-test.sh`](scripts/load-test.sh) ran. Raw samples are in [`results/standard.txt`](results/standard.txt) (JVM, 51 samples) and [`results/native.txt`](results/native.txt) (native, 55 samples). They were committed in January 2025. The logs do not record the image tag or the machine.

### What the numbers show

- **Image size:** the native image is 55% smaller than the single-stage JDK image. It is only 9% smaller than the distroless JVM image (122.9 MB against 135.3 MB), because its runtime stage is `ubuntu:22.04` with extra packages installed. Unpacked on disk it is not smaller at all: `docker images` shows 297 MB against 283 MB.
- **Startup:** the native build started about 20 times faster than the distroless JVM build. The 5 runs ranged from 7.4 to 9.7 s for v2 and from 0.42 to 0.47 s for v4.
- **Memory:** against the JVM run, real memory for the native build was 39% lower at peak and 40% lower on average. Virtual memory was about 81% lower (1.7 GB against 8.9 GB).
- **CPU:** average CPU was 92% lower (1.6% against 19.6%) and peak CPU 96% lower (7% against 160%). The run is short, so the JVM figures include its warm-up. This says nothing about throughput.

### Memory and CPU graphs

The two graphs use different scales on both y axes, so compare the numbers on the axes and not the shapes.

JVM:

![Line graph of the JVM run over about 50 seconds. CPU peaks near 160% about 5 seconds in, then mostly stays under 30%. Real memory holds at about 320 to 350 MB.](results/standard.png)

GraalVM native:

![Line graph of the native run over about 54 seconds. CPU never goes above 7%. Real memory holds at about 198 MB, then steps up to 214 MB at 35 seconds.](results/native.png)

## The variants

### Multi-stage build (v1)

A build stage compiles the jar with Gradle. A second stage copies only the jar into the runtime image. The runtime image here is still a full JDK. v2 changes that.

<details>
<summary><strong>The <code>optomised-v1</code> Dockerfile</strong></summary>

This is the [`optomised-v1` Dockerfile](https://github.com/mm-camelcase/user-service/blob/optomised-v1/Dockerfile):

```dockerfile
# Stage 1: Build
FROM gradle:8.3-jdk17 AS builder
WORKDIR /app

# Copy Gradle files for dependency caching
COPY gradle /app/gradle
COPY gradlew /app/gradlew
COPY build.gradle /app/build.gradle
COPY settings.gradle /app/settings.gradle

# Pre-fetch dependencies
RUN ./gradlew dependencies --no-daemon

# Copy the rest of the source code
COPY src /app/src

# Build the application
RUN ./gradlew build --no-daemon

# Stage 2: Runtime
FROM azul/zulu-openjdk:17-latest
WORKDIR /app

# Copy the JAR from the build stage
COPY --from=builder /app/build/libs/user-*-SNAPSHOT.jar /app/user.jar

# Expose the port
EXPOSE 8080

# Set the command to run the application
CMD ["sh", "-c", "java -jar /app/user.jar"]
```

</details>

### Distroless runtime (v2)

The runtime stage changes to [`gcr.io/distroless/java17`](https://github.com/mm-camelcase/user-service/blob/optomised-v2/Dockerfile#L21), which has no shell or package manager. The compressed image drops from 239.2 MB to 135.3 MB.

### CI caching (v3)

The Dockerfile is the same as v2. The change is in the [`optomised-v3` workflow](https://github.com/mm-camelcase/user-service/blob/optomised-v3/.github/workflows/build-and-deploy.yml), which uses `actions/cache` for two things:

- the Gradle caches and wrapper on the runner, keyed on the Gradle files;
- the Docker Buildx layer cache, keyed on the branch name and the Dockerfile.

The aim is that a change to Java source alone does not repeat the earlier steps of the build. Build and push times were not captured in committed logs, so none are quoted here.

### GraalVM native image (v4)

The [`optomised-v4` Dockerfile](https://github.com/mm-camelcase/user-service/blob/optomised-v4/Dockerfile#L15) compiles the service with the GraalVM `nativeCompile` Gradle task and copies the executable into `ubuntu:22.04`. No JVM is needed at run time. The published image dates from 3 January 2025 and the branch no longer builds (see [Limits](#limits)).

The usual trade-offs of native images are longer builds, platform-specific binaries, and extra configuration for code that relies on reflection. Build time was not measured here.

## Limits

The measurements:

- Memory and CPU come from one run of each build. The load is light and sequential: a couple of hundred `curl` requests with pauses between them.
- Startup times are from a development machine that was also doing other work. They depend heavily on the machine and on what else it is running.
- Sampling once a second can miss short peaks.
- The builds are not identical apart from packaging. The v4 branch also adds Micrometer Prometheus dependencies and an actuator endpoint.
- Startup was measured for v2 and v4 only. Memory and CPU were measured for v4 and for one JVM run, and the variant of that JVM run was not recorded. Build time, and CI build and push times, were not measured.

What builds today (checked 24 December 2026):

- v1 and v2 build. v3 has the same Dockerfile as v2 and was not built separately.
- v4 does **not** build. The branch head asks for `io.micrometer:micrometer-system`, which does not exist. The commit before it, `9e445f3`, gets further, then fails because the GraalVM 22.3 builder image cannot download `native-image`: the component catalogue it uses returns 404. Use the published image.
- v0.5 does not build. It copies a jar built outside Docker, and its base image `openjdk:17-jdk-slim` is no longer on Docker Hub.

## Work on it

```sh
bash -n scripts/load-test.sh
```

It reads the load script for syntax errors and sends nothing. There is no test suite and no CI workflow here.

Coding agents: read [`AGENTS.md`](AGENTS.md) first. It has the rules for changing or adding a number in this README.

## Related

- [user-service](https://github.com/mm-camelcase/user-service): the Java code, Dockerfiles and CI workflows, one branch for each variant.
- [`camelcasemm/user-service` on Docker Hub](https://hub.docker.com/r/camelcasemm/user-service/tags): the published image for each variant.
- [psrecord](https://github.com/astrofrog/psrecord): the tool that records CPU and memory.

## Licence

[MIT](LICENSE)
