# Session 2 Setup

Do these steps before you start the Session 2 lab. Session 2 needs three new things: Docker (for the Gitea service), the updated files of this repo, and three Python tools (ruff, pytest, pre-commit).

> Windows users run all commands inside the Ubuntu window (WSL2), not PowerShell.
> If the line starts with `PS C:\...>`, you are in PowerShell. In Ubuntu you see something like `name@pc:~$`.

## 1. Install Docker

### Ubuntu and WSL

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2 docker-buildx
```

```bash
sudo systemctl enable --now docker && sudo usermod -aG docker $USER
```

After this command, log out and log in again once. In WSL: close the Ubuntu window, run `wsl --shutdown` in PowerShell, and open Ubuntu again.

Do not install Docker Desktop on Windows; in this course Docker runs inside Ubuntu itself.

### macOS

With [Homebrew](https://brew.sh):

```bash
brew install colima docker docker-compose docker-buildx
```

```bash
mkdir -p ~/.docker/cli-plugins && ln -sfn $(brew --prefix)/opt/docker-compose/bin/docker-compose ~/.docker/cli-plugins/docker-compose
```

```bash
colima start --cpu 4 --memory 8
```

If Docker Desktop is already installed, that is enough and you do not need to install Colima; just open it.

## 2. Check Docker

```bash
docker version && docker compose version
```

```bash
docker run --rm hello-world
```

You should see `Hello from Docker!`.

## 3. Update the course repo

If you already cloned it:

```bash
git -C ~/mlops-lab pull
```

If not:

```bash
git clone https://github.com/srsalari/MLOps-Fundamental.git ~/mlops-lab
```

## 4. Download the Gitea service image

It is about 270 MB:

```bash
cd ~/mlops-lab/compose && cp -n .env.example .env; docker compose pull gitea
```

```bash
docker images | grep gitea
```

You should see `gitea/gitea` with tag `1.27.3`.

If the download stops with a 403 error or a timeout, get the image file from the instructor and load it like this:

```bash
gunzip -c gitea-1.27.3.tar.gz | docker load
```

## 5. Python tools

These three commands download the tools and keep them in the uv cache so that installing them in the lab is fast. They do not touch your project:

```bash
uvx ruff --version
```

```bash
uvx pytest --version
```

```bash
uvx pre-commit --version
```

## 6. Final check

```bash
git --version && uv --version && make --version | head -1 && docker compose version
```

```bash
cd ~/work/churn-mlops && make train
```

The last command should print this:

```
{'roc_auc': 0.802, 'f1': 0.5969}
```

If you do not have the Session 1 project, first do the [Session 1 guide](../s01/README.md).

## Editor

Use VS Code or `nano` to edit files. TextEdit and Notepad are not suitable, because they capitalize letters automatically and insert Tabs, and YAML files give errors with Tabs.

Using `nano`: save with Ctrl+O and Enter, exit with Ctrl+X.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `permission denied ... docker.sock` | Log out and log in again; in WSL run `wsl --shutdown` in PowerShell |
| `Cannot connect to the Docker daemon` | Ubuntu: `sudo systemctl start docker`; Mac: `colima start` or open Docker Desktop |
| `System has not been booted with systemd` (WSL) | `sudo service docker start` |
| `The token '&&' is not a valid statement separator` | You ran the command in PowerShell; open the Ubuntu window |
| `docker compose pull` gave a 403 error or a timeout | Get the image file from the instructor (Step 4) |
| `command not found: uvx` | Close the terminal and open it again; if it is still missing, install `uv` again ([Session 1](../s01/README.md)) |

After these steps, go to the [Session 2 lab guide](README.md).
