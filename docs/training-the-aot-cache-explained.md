# Training the JDK AOT cache, explained simply

Two ways to build an image with a JDK AOT cache, what each one gives you, and the traps to avoid.

## The idea in one paragraph

When a Java app starts, the JVM reads thousands of classes from jar files and gets each one ready to run. It does
this from scratch on every start. A **JDK AOT cache** (Java 25) is a file, `app.aot`, made during a **rehearsal
run**: the JVM watches what the app loads and saves the prepared result. On the real start it picks those classes up
ready-made instead of redoing the work.

> **Analogy:** a rehearsal before a play. The actors only know the scenes they rehearsed. Anything you skipped,
> they still have to work out live on the night.

The JDK calls the rehearsal run **training**. Two JVM flags matter:

| Flag | When | What it does |
|---|---|---|
| `-XX:AOTCacheOutput=app.aot` | the rehearsal | **records** a cache and writes it when the JVM exits |
| `-XX:AOTCache=app.aot` | every real start | **uses** the cache |

So the whole question is: **where does the rehearsal happen, and what does it get to rehearse?**

## Scenario 1: rehearse at build time, with no network

You build the image, start the app once inside `docker build`, and save the cache into the image. The build machine
can't reach Config Server, Vault or the database.

```dockerfile
# Rehearsal: start the app, let Spring finish starting, then exit. No network at all.
RUN --network=none java \
      -XX:AOTCacheOutput=/app/app.aot \
      -Dspring.config.additional-location=optional:classpath:/build-time.yml \
      -Dspring.context.exit=onRefresh \
      -jar /app/app.jar

# Every real start uses the cache
ENTRYPOINT ["java", "-XX:AOTCache=/app/app.aot", "-jar", "/app/app.jar"]
```

- `-Dspring.context.exit=onRefresh` means: start Spring fully, then exit before serving any request.
- `build-time.yml` points Config Server and Vault at fake hosts with fail-fast off, so the app starts without them.
  The database client doesn't connect until it's first used, so it doesn't need a database either.

**One `docker build` does it all.** `RUN` executes during the build, and whatever it writes is saved into the image.
So the rehearsal runs, the JVM writes `/app/app.aot`, and the finished image already contains the cache. There's no
second step.

> **`RUN` vs `docker run`:** easy to mix up, very different.
>
> | | Runs when | Does its output end up in an image? |
> |---|---|---|
> | `RUN` in a Dockerfile | during `docker build` | **yes**, it's saved into the image |
> | `docker run` / deploying | when a container starts | **no**, it disappears with the container unless you copy it out |
>
> That's why scenario 2 below needs an extra build step and scenario 1 doesn't.

**What it rehearses:** startup only. Handling a request (JSON, validation, database queries) never happened, so
none of that is in the cache.

**Example of a gap:** the Vault client never really ran during the rehearsal, so its classes aren't in the cache. In
production they load from the jar the normal way. Nothing breaks. You just get less speed-up for that part.

**Good:** simple, repeatable, works in any CI, and touches no real systems.
**Not so good:** only startup gets faster.

Examples 01–05 in this repo do exactly this.

## Scenario 2: deploy it, send real traffic, then build the final image

You build an image **without** a cache, deploy it somewhere real (staging, say) with recording on, send it traffic,
stop it, and bake the recorded cache into a final image.

```text
1. build      app:untrained            (no cache)
2. deploy     app:untrained to staging, started with -XX:AOTCacheOutput=/out/app.aot
3. traffic    real or replayed requests hit it for a while
4. stop       SIGTERM -> clean exit -> the JVM writes /out/app.aot
5. bake       FROM app:untrained + COPY app.aot   ->  app:trained
6. ship       app:trained to production
```

Here the rehearsal happens in a running container (step 2), not in a `RUN` line, so the cache isn't in any image yet.
Step 5 is a second, small `docker build` that puts it in.

### Step by step, with plain Docker

The same steps as commands you can run on one machine. Example 06's `training-pipeline.sh` does the same thing with
`docker compose`.

**1. Build the image without a cache.** It's the normal Dockerfile minus the training `RUN` line. Example 06 does
this with a build stage: `docker build --target untrained`.

```bash
docker build -t app:untrained .
```

**2. Start it with recording on.** Same image, same JVM flags as production, but `-XX:AOTCacheOutput` (record)
instead of `-XX:AOTCache` (use). Point it at the environment it should talk to, staging for example.

```bash
docker run -d --name trainer \
  -p 8080:8080 \
  --env-file staging.env \
  --entrypoint java \
  app:untrained \
  -XX:AOTCacheOutput=/tmp/app.aot -jar /app/app.jar
```

- **No `--rm`.** You need the container to still exist after it stops, so you can copy the file out (step 5).
- **`/tmp`, not `/app`.** The app usually runs as a non-root user that can't write to `/app`, but anyone can write
  to `/tmp`.
- **Same JVM flags as production.** The image's `JDK_JAVA_OPTIONS` (GC, memory) apply automatically if you don't
  override them. Training with different flags than you run with can make the JVM reject the cache later.

**3. Wait until it's up, then send it traffic.** Hit a mix of what users really do: reads, writes, searches, a few
bad requests that return errors. The more of the app's code the traffic touches, the more ends up in the cache.

```bash
until curl -fs localhost:8080/actuator/health >/dev/null; do sleep 1; done

for i in $(seq 1 3000); do
  curl -s "localhost:8080/api/orders?page=$((i % 10))" >/dev/null       # reads
  curl -s -X POST localhost:8080/api/orders -H 'Content-Type: application/json' \
       -d '{"item":"book","qty":1}' >/dev/null                           # writes
  curl -s localhost:8080/api/orders/does-not-exist >/dev/null             # an error path
done
```

In real life you'd use a load tool (k6, Gatling, `hey`) or replay recorded production requests instead of a `for`
loop.

**4. Stop it cleanly, and give it time.** `docker stop` sends SIGTERM, then waits up to `-t` seconds before forcing.
The JVM writes the cache *after* the app shuts down, which can take a few seconds, so be generous.

```bash
docker stop -t 300 trainer
docker logs trainer 2>&1 | grep "AOTCache creation is complete"     # no match = no cache
```

**5. Copy the cache out, then delete the container.** `docker cp` works on a stopped container.

```bash
mkdir -p out
docker cp trainer:/tmp/app.aot out/app.aot
docker rm trainer
ls -lh out/app.aot
```

**6. Bake it into the final image.** A tiny Dockerfile that adds only `app.aot` on top of the image you trained:

```dockerfile
# Dockerfile.trained
ARG BASE
FROM ${BASE}                                # the EXACT image that was trained
COPY app.aot /app/app.aot
ENTRYPOINT ["java", "-XX:AOTCache=/app/app.aot", "-jar", "/app/app.jar"]
```

```bash
docker build -f Dockerfile.trained --build-arg BASE=app:untrained -t app:trained out/
```

- **`out/` is the build context,** so `app.aot` is the only file Docker can see. Nothing else from the training run
  (logs, env files, secrets) can sneak into the image.
- **In CI, pass `BASE` by digest** (`registry/app@sha256:...`), not by tag. A tag can be moved to a different build
  between steps 1 and 6, and then the cache won't match.

**7. Check the cache is used.** Start the final image once with `-XX:AOTMode=on`. That tells the JVM to **refuse to
start** if it can't use the cache, instead of quietly starting without it.

```bash
docker run --rm --env-file staging.env --entrypoint java app:trained \
  -XX:AOTCache=/app/app.aot -XX:AOTMode=on -Dspring.context.exit=onRefresh -jar /app/app.jar
```

If it starts (and Spring exits right after starting, thanks to `onRefresh`), the cache is good. If the JVM stops
with an error about the AOT cache, the image and the cache don't match: go back and check step 6's `BASE`.

### The same on Kubernetes

The steps are the same. Three things change:

```yaml
spec:
  terminationGracePeriodSeconds: 300           # step 4: time for the JVM to write the cache
  containers:
    - name: trainer
      image: registry/app@sha256:...           # app:untrained, by digest
      command: ["java", "-XX:AOTCacheOutput=/aot/app.aot", "-jar", "/app/app.jar"]
      volumeMounts:
        - { name: aot, mountPath: /aot }
  volumes:
    - name: aot
      persistentVolumeClaim: { claimName: aot-training }   # step 5: survives the pod
```

- `kubectl delete pod` (or scaling to 0) sends SIGTERM, like `docker stop`.
- The cache is written as the pod shuts down, so it must go to a volume that outlives the pod (a PersistentVolume),
  not to the container's own filesystem or an `emptyDir`.
- A CI job then reads `app.aot` from that volume and runs step 6.

**What it rehearses:** startup **and** the code that handles requests, plus notes for the JIT compiler about which
methods are busy.

**Good:** the best cache you can get. The first requests are faster, not just startup.
**Not so good:** more moving parts, and every code change means doing the loop again.

### The traps in scenario 2

1. **Bake on top of the exact image you rehearsed.** The JVM only accepts a cache made with the same JDK and the same
   app files (down to sizes and timestamps). If you rebuild from source instead, the JVM prints a warning and starts
   **without** the cache. Nothing fails, so it's easy to miss that you lost the gain.
2. **The cache is written on a clean exit only.** Stop the app with SIGTERM and give it time. In Kubernetes, raise
   `terminationGracePeriodSeconds`. A `kill -9` or OOM kill means no file.
3. **Make sure you can get the file back.** With Docker, don't use `--rm`, and `docker cp` it out after the stop. On
   Kubernetes, write it to a PersistentVolume. A pod's own filesystem goes away with the pod.
4. **Recording makes the app a bit slower.** Rehearse in staging or on a canary, not with real users.
5. **Every run is different.** The cache reflects whatever traffic arrived during the rehearsal, so two runs won't
   give the same file.

**Not a trap: secrets.** The cache holds prepared classes and notes about which code is busy. It does not hold your
app's data or objects, so passwords fetched from Vault during the rehearsal don't end up in the image. (That's a
difference from CRaC, which snapshots the whole running app.)

## The middle path (example 06)

You can get scenario 2's better cache without touching a real environment. In the CI pipeline:

1. start **throwaway** copies of Config Server, Vault and the database, with fake data;
2. run the untrained image against them with recording on;
3. send it a script of typical requests;
4. stop it cleanly, then bake the cache into the final image as above.

That's what example 06 does (`training-pipeline.sh`).

## Side by side

| | Scenario 1: build time | Middle path (06) | Scenario 2: real environment |
|---|---|---|---|
| Where the rehearsal runs | `docker build`, no network | CI, with throwaway services | staging or canary |
| What it rehearses | startup | startup + requests (scripted) | startup + requests (real) |
| Touches real systems | no | no | yes |
| Same result every time | yes | mostly | no |
| Effort | low | medium | high |

## What you actually gain

Measured in example 06 (median of 5 runs, same machine):

| | No cache | Startup-only cache (scenario 1) | Cache rehearsed with requests (06) |
|---|---|---|---|
| Startup | 1.11s | 0.47s | 0.42s |
| First request | 62 ms | 54 ms | 27 ms |

**In short:** scenario 1 gets you most of the **startup** gain. Rehearsing with requests, through the middle path or
scenario 2, mainly makes the **first requests** faster.

## Which one should I pick?

- **Want faster starts with the least fuss?** Scenario 1.
- **Want faster first requests too, without touching real systems?** The middle path.
- **Need the cache to match real production traffic closely?** Scenario 2, as long as you can avoid the traps above.
