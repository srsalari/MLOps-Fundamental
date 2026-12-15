# Lab Services Guide

This folder starts the three main services of the course with **Docker Compose**: SeaweedFS (S3 storage), MLflow and Gitea. The fourth service, the Gitea runner, is started only in Session 13. All the settings are in the `docker-compose.yml` file, and each part is also explained in comments inside the file itself.

## Files in this folder

| Path | Purpose | Session |
| --- | --- | --- |
| `docker-compose.yml` | Defines the services, ports, volumes and network | 2 to 13 |
| `.env.example` | A template of the lab keys; you copy it to `.env` | 3 onward |
| `seaweedfs/s3.json` | The S3 user and keys | 3 to 7 |
| `mlflow/Dockerfile` | Builds the MLflow server image | 6 to 8 |
| `gitea-runner/config.yaml` | Runner settings for CI | 13 |

## Start, stop and check

Create the keys from the template, only once:

```bash
cp .env.example .env
```

Start all the main services:

```bash
docker compose up -d
```

Check the status of the services (the STATUS column should be `Up`, and `healthy` for SeaweedFS):

```bash
docker compose ps
```

See the logs of one service (press `Ctrl+C` to leave):

```bash
docker compose logs -f mlflow
```

Stop the services without losing data:

```bash
docker compose down
```

> **Important warning:** Never run `docker compose down -v` in class. The `-v` option deletes all volumes. This means all Gitea repos and users, all MLflow runs and models, and all SeaweedFS files are destroyed, and there is no way back. The command `docker compose down` without `-v` is safe.

## The `.env` file and its keys

The `.env` file is not in Git (it is in gitignore) and stays only on your laptop. Its keys are for the lab only and are not used anywhere else.

```bash
S3_ACCESS_KEY=mlops-lab-key
S3_SECRET_KEY=mlops-lab-secret-change-me
RUNNER_TOKEN=
```

- The values of `S3_ACCESS_KEY` and `S3_SECRET_KEY` must be exactly the same as in `seaweedfs/s3.json`. MLflow connects to SeaweedFS with these two keys.
- The value of `RUNNER_TOKEN` is created in the Gitea web interface in Session 13 and stays empty until then.
- You can change the image versions with variables such as `SEAWEEDFS_IMAGE`, `MLFLOW_SERVER_IMAGE`, `GITEA_IMAGE` and `ACT_RUNNER_IMAGE`. If they are not defined, the pinned version inside compose is used.

## The seaweedfs service (Sessions 3 to 7)

SeaweedFS is S3-compatible object storage. The DVC data (the bucket named `dvc`) and the MLflow artifacts (the bucket named `mlflow`) are kept here.

```yaml
image: ${SEAWEEDFS_IMAGE:-chrislusf/seaweedfs:4.45}
command: >
  server -dir=/data -ip=seaweedfs -ip.bind=0.0.0.0
  -master.volumeSizeLimitMB=1024 -volume.max=50
  -s3 -s3.port=8333 -s3.config=/etc/seaweedfs/s3.json
```

- The `server` command runs all parts of SeaweedFS (master, volume, filer and S3) in one process; this is the simplest mode for a laptop.
- The options `-master.volumeSizeLimitMB=1024` and `-volume.max=50` keep each volume small so that the laptop disk is not filled up in advance.
- The option `-s3.config` gives the users file to SeaweedFS.

Ports (all are open only on `127.0.0.1`, which means they cannot be reached from the classroom network):

| Port | Use |
| --- | --- |
| `8333` | S3 API; the DVC and MLflow tools connect to this port |
| `9333` | The master web interface, to see the cluster status |
| `8888` | The filer web interface, to see files and buckets |

Volumes: `seaweedfs-data` keeps the data, and the `s3.json` file is mounted read-only (`:ro`).

```yaml
healthcheck:
  test: ["CMD-SHELL", "wget -q -O /dev/null http://localhost:9333/cluster/status || exit 1"]
  interval: 10s
  timeout: 5s
  retries: 12
```

The health check asks the master every 10 seconds whether it is alive. It tolerates up to 12 failures (about two minutes). The MLflow service does not start until SeaweedFS is `healthy`. The option `restart: unless-stopped` makes it start again after a laptop reboot, unless you stopped it yourself.

## The `seaweedfs/s3.json` file

A JSON file cannot have comments, so its explanation is here. This file says who is allowed to use S3:

```json
{
  "identities": [
    {
      "name": "mlops-lab",
      "credentials": [
        { "accessKey": "mlops-lab-key", "secretKey": "mlops-lab-secret-change-me" }
      ],
      "actions": ["Admin", "Read", "Write", "List", "Tagging"]
    }
  ]
}
```

- The `identities` section is the list of S3 users. In the lab we have only one user.
- The value `name` is only a descriptive name.
- The `credentials` section is the key pair: `accessKey` is like a username and `secretKey` is like a password. These two must be equal to `S3_ACCESS_KEY` and `S3_SECRET_KEY` in `.env`, otherwise you get an access error (Access Denied).
- The `actions` section defines the permissions: `Admin` (create and delete buckets), `Read`, `Write`, `List` and `Tagging`.
- These keys are for class only. In any real environment, always change them (this is also why the secret name contains `change-me`).

## The mlflow service (Sessions 6 to 8)

The MLflow server stores the runs, parameters, metrics and the Model Registry.

```yaml
build:
  context: ./mlflow
  args:
    MLFLOW_VERSION: "3.17.2"
    BOTO3_VERSION: "1.43.95"
depends_on:
  seaweedfs:
    condition: service_healthy
```

- The image is built from `mlflow/Dockerfile`, and the versions are pinned so that all students have the same version.
- The `depends_on` section with the condition `service_healthy` means MLflow starts after SeaweedFS is ready.

Environment variables:

```yaml
environment:
  MLFLOW_S3_ENDPOINT_URL: http://seaweedfs:8333
  AWS_ACCESS_KEY_ID: ${S3_ACCESS_KEY}
  AWS_SECRET_ACCESS_KEY: ${S3_SECRET_KEY}
  AWS_DEFAULT_REGION: us-east-1
```

The boto3 library inside MLflow reads these four variables so that it connects to SeaweedFS instead of AWS. The address `seaweedfs:8333` makes sense only inside the Docker network. The region value has no effect, but boto3 requires it to exist.

```yaml
command: >
  mlflow server --host 0.0.0.0 --port 5000
  --backend-store-uri sqlite:////mlflow/mlflow.db
  --artifacts-destination s3://mlflow/
  --serve-artifacts
  --allowed-hosts localhost,localhost:5050,127.0.0.1,127.0.0.1:5050,mlflow,mlflow:5000
```

- The option `--backend-store-uri` stores the run information in a SQLite file (enough and simple for class).
- The option `--artifacts-destination` sends the model files and plots to the bucket named `mlflow` in SeaweedFS.
- The option `--serve-artifacts` means the MLflow server itself acts as a middleman for artifact upload and download (proxied artifacts). This is why the student's code only knows the address `http://localhost:5050` and needs no S3 key.
- The option `--allowed-hosts` is required in MLflow 3: a request whose Host header is not in this list is rejected. You connect with `localhost:5050` and other containers connect with `mlflow:5000`.

Port: `127.0.0.1:5050:5000` means port `5050` of the laptop is connected to port `5000` inside the container. Port `5000` on macOS is often used by AirPlay, which is why we chose `5050`.

Volume: `mlflow-db` keeps the `/mlflow` folder, which contains the `mlflow.db` file.

## The `mlflow/Dockerfile` file

```dockerfile
FROM ${PYTHON_BASE_IMAGE}
ARG MLFLOW_VERSION=3.17.2
ARG BOTO3_VERSION=1.43.95
RUN pip install --no-cache-dir "mlflow==${MLFLOW_VERSION}" "boto3==${BOTO3_VERSION}" \
 && useradd --uid 1000 --create-home mlflow && mkdir /mlflow && chown mlflow /mlflow
USER mlflow
WORKDIR /mlflow
EXPOSE 5000
```

- The base image is `python:3.12-slim-bookworm` (small and light).
- The build installs only `mlflow` and `boto3`, with exact versions. boto3 is the library that talks to S3.
- Then a normal user `mlflow` with ID 1000 is created so that the server does not run as root.
- The `EXPOSE 5000` instruction is documentation only; the real port opening is done in compose.
- If you have no internet, the variables `PIP_INDEX_URL` or `PIP_FIND_LINKS` can point pip to a classroom mirror or a local wheelhouse.

## The gitea service (from Session 2)

The Gitea service is the local Git server of the course, and CI (Gitea Actions) also runs on it.

```yaml
environment:
  GITEA__database__DB_TYPE: sqlite3
  GITEA__server__ROOT_URL: http://localhost:3000/
  GITEA__server__SSH_PORT: "2222"
  GITEA__security__INSTALL_LOCK: "true"
  GITEA__service__DISABLE_REGISTRATION: "true"
  GITEA__actions__ENABLED: "true"
  GITEA__actions__DEFAULT_ACTIONS_URL: self
```

The name of each variable has the form `GITEA__<section>__<key>` and is equivalent to one line in the `app.ini` file.

- The value `sqlite3` means no separate database container is needed.
- The value `ROOT_URL` is used in clone links and web pages.
- The value `INSTALL_LOCK` skips the first-time install wizard.
- The value `DISABLE_REGISTRATION` closes open sign-up; the instructor creates the users.
- The value `DEFAULT_ACTIONS_URL: self` means actions are taken from Gitea itself and no request goes to github.com (offline environment).

Ports: `3000` for the web and Git over HTTP, and `2222` for Git over SSH (it is connected to port 22 inside the container; port 22 of the laptop itself stays free). The volume named `gitea-data` keeps the repos, users and database.

## The gitea-runner service (Session 13)

```yaml
profiles: ["ci"]
depends_on: [gitea]
environment:
  CONFIG_FILE: /config.yaml
  GITEA_INSTANCE_URL: http://gitea:3000
  GITEA_RUNNER_REGISTRATION_TOKEN: ${RUNNER_TOKEN}
  GITEA_RUNNER_NAME: laptop-runner
```

- The `profiles: ["ci"]` section means this service does not start with a normal `docker compose up -d`. In Session 13 it is started with this command:

```bash
docker compose --profile ci up -d
```

- You must create the `RUNNER_TOKEN` value in Gitea beforehand and put it in `.env`.
- The path `/var/run/docker.sock` lets the runner run jobs in new containers on the laptop's Docker.
- The volume named `gitea-runner-data` keeps the runner registration so it is not repeated every time.

The `gitea-runner/config.yaml` file:

```yaml
runner:
  capacity: 1
  timeout: 30m
  labels:
    - "ubuntu-latest:docker://mlops/ci-job:1.0"
container:
  network: mlops-lab
  force_pull: false
  privileged: false
  valid_volumes:
    - /var/run/docker.sock
    - mlops-uv-cache
  options: "-v mlops-uv-cache:/root/.cache/uv"
```

- The value `capacity: 1` means only one job runs at a time so that a 16 GB laptop is not under pressure.
- The value `timeout: 30m` stops jobs that take longer than 30 minutes.
- The label `ubuntu-latest` is connected to the ready-made course image (`mlops/ci-job:1.0`), so jobs with `runs-on: ubuntu-latest` run inside it.
- The value `network: mlops-lab` lets the job containers reach the services by the names `gitea`, `mlflow` and `seaweedfs`.
- The `options` setting attaches a volume named `mlops-uv-cache` to every job, and `valid_volumes` allows this. The Python libraries that `uv` downloads stay there, so the second CI run spends about one second on installing instead of 20 to 50 seconds on downloading (our measurement: the volume is about 800 MB). The runner itself gives the Docker socket to the job; do not write it again in `options`, otherwise the job fails to start with a `Duplicate mount point` error.
- The value `force_pull: false` means the local image is used and no internet is needed. The value `privileged: false` gives jobs no extra access.

## Volumes and network

```yaml
volumes:
  seaweedfs-data:
  mlflow-db:
  gitea-data:
  gitea-runner-data:

networks:
  default:
    name: mlops-lab
```

Named volumes are stored outside the containers and are not deleted by `docker compose down`, but `docker compose down -v` deletes all of them. The `mlops-lab` network has a fixed name so that containers can find each other by service name and the runner can also connect to it. The project name (`name: mlops-lab`) is fixed as well.

## Quick troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| The error `port is already allocated` | Another program holds the port; close it and run `docker compose up -d` again |
| MLflow does not start | Check `docker compose logs mlflow`; usually SeaweedFS is not `healthy` yet, or `.env` was not created |
| An Access Denied error during upload | The keys in `.env` and `s3.json` are not the same |
| An Invalid Host header error in MLflow | The address you use is not in `--allowed-hosts` |
| The runner does not register | The `RUNNER_TOKEN` value is empty or wrong |

## Questions to think about

1. If we run `docker compose down -v`, which data is lost and which remains?
2. Why did we bind all ports to `127.0.0.1` and not open them on `0.0.0.0`?
3. If we remove `--serve-artifacts`, what extra does the student's code need to upload a model?

