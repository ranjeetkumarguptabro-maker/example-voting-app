# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.

## Vote Docker Smoke Test (PR CI)

The workflow in `.github/workflows/vote-smoke-test.yml` runs on pull requests (on `ubuntu-24.04` with `contents: read` permission only, no secrets, and no image push).

### What it checks
- Builds `./vote/Dockerfile` (default `final` stage) using `./vote` as the build context from the PR checkout.
- Starts a container from that image with container port `80` mapped to `127.0.0.1:8080`.
- Polls `GET /` every 2 seconds for up to 30 seconds (15 attempts), failing early if the container exits and requiring an HTTP `200` response.
- If the check fails, it prints container status and `docker logs` before removing the container so failures are easier to debug.

### How to rerun
- **In GitHub Actions:** Open the PR's **Checks** tab and click **Re-run jobs** (or push a new commit to the PR branch, or run `gh run rerun <run-id>`).
- **Locally with Docker:**
  ```shell
  docker build -f ./vote/Dockerfile -t vote-ci-test:local ./vote
  docker run -d --name vote-ci-test -p 127.0.0.1:8080:80 vote-ci-test:local
  curl -fsS -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/
  docker rm -f vote-ci-test
  ```

### Limitation
The smoke test only checks that the `vote` container starts and serves HTTP `200` on `GET /`. It does not test submitting votes (`POST /`) or integration with Redis, the worker, Postgres, or the `result` app, and because `./vote/requirements.txt` has unpinned dependencies, upstream package releases can still change build or runtime behavior between runs.

### Tested environment
- Baseline commit: `63e9150ca17af4ed05880d4245e486481f73fcb4`
- Verified workflow commit: `3e47097b9359f2e2f692bd47ae5d2d0167046755` (tested via PR check on `dfe78e6458b37b342703bd15227c99e73c97dfb0`; this commit adds these environment notes and re-runs the same check)
- Runner: GitHub-hosted `ubuntu-24.04` (Ubuntu 24.04.5 LTS, runner `2.338.2`)
- Docker: `28.0.4` (`build b8034c0`)
- curl: `8.5.0`
- git: `2.56.1`
