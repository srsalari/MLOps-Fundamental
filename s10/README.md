# Session 10 Lab — Deploy on a VM with Ansible (Infrastructure as Code)

In Session 9 you put the service in an image. But many organizations still run their services on a **virtual machine (VM)** or a normal server, without Kubernetes. In this lab you deploy the same churn service on an Ubuntu VM, the way a real engineer does it: the app runs as a **systemd service** (if it crashes, it comes back by itself), **Nginx** stands in front of it as a reverse proxy, the logs are **rotated**, and the whole job is done not by hand but by an **Ansible playbook**. That means the infrastructure is code in Git (**IaC**), it can be repeated, and running it twice does no harm. At the end you write a `RUNBOOK.md` and practice a real rollback.

Approximate time: 75 minutes.

An honest note: our "VM" in this lab is actually a **container** that behaves like a VM (Ubuntu 24.04 with systemd and SSH). The reason is that this works the same on macOS, Linux and WSL with only Docker, and nothing extra needs to be installed. You will see the real difference from a VM yourself in Step 2. If you want a real VM, you can use **Multipass** (you meet it in Session 11); the playbook stays the same and only the address in the inventory changes.

## Before you start

1. Your Session 9 project must be in good shape: `main` has the tag `v0.7.0`, the `churn` model has `@champion` in the Registry, and you have not deleted the earlier services (SeaweedFS and MLflow). In other words, you did not run `docker compose down -v`.
2. Run the readiness check:

```bash
~/mlops-lab/s10/preflight.sh
```

If it reports an error, the message tells you how to fix it. Then update the course repo and keep the path of this folder in a variable:

```bash
git -C ~/mlops-lab pull
```

```bash
K=~/mlops-lab/s10
```

In this session you do all the work in one terminal (except for the moments when you are inside the VM, which you will notice yourself). If you close the terminal, run the `K=...` line again. Windows users run every command inside Ubuntu (WSL2), not PowerShell; Docker is installed inside that same Ubuntu (Session 2) and must be running. macOS users: Docker Desktop (or Colima) must be running.

## Concepts at a glance

| Term | Meaning |
| --- | --- |
| VM (virtual machine) | A software computer with its own operating system and its own kernel. Still common in banks, big companies and older systems |
| container vs VM | A container shares the kernel with the host and is lighter; a VM has its own kernel. Our practice "VM" is a container |
| systemd | The Linux service manager: it starts the program, brings it up after a reboot, and starts it again if it dies |
| unit | The file that describes a service for systemd (`churn-api.service`) |
| reverse proxy | A program (here Nginx) that receives requests from outside and passes them to the program behind it; our API listens only on the VM itself |
| log rotation | We archive and compress the log every day so the disk does not fill up (the `logrotate` tool) |
| IaC | We keep the infrastructure and the server setup as text files in Git, not as scattered clicks and commands |
| Ansible | A tool that does work on servers over SSH; it needs no special program on the server (only Python) |
| inventory | The list of servers that Ansible manages (`inventory.ini`) |
| playbook | A YAML file that says what state the server must be in (`deploy.yml`) |
| task and module | A task is one step of the playbook, and each task calls a module (for example `apt`, `copy`, `template`) |
| handler | A task that runs only when another task has "changed" something (like a restart after a config file changes) |
| template | A config file with blanks (`{{ model_uri }}`) that Ansible fills in (Jinja2 format) |
| idempotency | Running the playbook again when nothing has changed makes no changes (`changed=0`) |
| `--check` and `--diff` | A trial run: say what would change and show the file differences, without really changing anything |
| Terraform | An IaC tool for **creating** infrastructure (the VM itself, the network, the disk in the cloud). Ansible is for **configuring** inside the machine. In this course it is only an introduction and has no lab |
| runbook | A short document for the person who looks after the service at three in the morning: how do I check it, how do I restart it, how do I go back, who do I call |

## End result

- A practice VM (`mlops-vm`) that starts with `make vm-up` and is reachable over SSH on port 2223
- The `churn-api` service on the VM as a systemd service, with Nginx in front of it (on your laptop: `http://localhost:8090`)
- A `deploy/` folder with the inventory, the playbook and the templates, which builds everything with one command (`make deploy`)
- A `RUNBOOK.md` file in the project root
- The ability to quickly roll back to the previous model version (`make rollback VERSION=1`)
- The code in Git with the version tag `v0.8.0`

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `vm/Dockerfile` | stays here (built with `make vm-image`) | Builds the practice "VM" image: Ubuntu 24.04 with systemd, SSH and Nginx |
| `deploy/ansible.cfg` | the `deploy/` folder in the project | Ansible settings: user, SSH key, Python path |
| `deploy/inventory.ini` | the `deploy/` folder in the project | The list of servers (only `mlops-vm`) |
| `deploy/deploy.yml` | the `deploy/` folder in the project | The deployment playbook |
| `deploy/templates/*.j2` | the `deploy/templates/` folder in the project | Four templates: the config file, the service unit, logrotate, the Nginx site |
| `Makefile` | project root (replaces the Session 9 Makefile) | The new targets `vm-image`, `vm-up`, `vm-ssh`, `release`, `deploy`, `rollback` |
| `preflight.sh` | run from this folder | Readiness check before class |

Line-by-line explanation of this session's files: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

---

## Step 1 — Starting state and the practice VM (10 min)

```bash
cd ~/work/churn-mlops && git switch main && git pull
```

```bash
git describe --tags
```

Expected: `v0.7.0` (if you merged the Session 9 homework you see something like `v0.7.0-2-g1a2b3c4`; that is fine)

```bash
git switch -c feature/vm-deploy
```

Start the services from earlier sessions. Our VM joins the `mlops-lab` network and must be able to see MLflow there:

```bash
cd ~/mlops-lab/compose && docker compose up -d seaweedfs mlflow
```

```bash
curl -s http://localhost:5050/health
```

Expected: `OK`

```bash
cd ~/work/churn-mlops
```

Replace the Session 9 Makefile with the Makefile of this session (all the earlier targets are in it):

```bash
cp $K/Makefile .
```

Now build the "VM" image. The instructor may have given you the ready-made image in the offline bundle; in that case skip this step and look at `docker images mlops/practice-vm`. If it is not there:

```bash
make vm-image
```

Expected: the build takes 50 to 90 seconds (it downloads Ubuntu packages from the internet) and ends without errors. Look at the size of the image:

```bash
docker images mlops/practice-vm:24.04
```

Expected: one row for `mlops/practice-vm` with the tag `24.04` and a size of about 282MB.

Now start the VM:

```bash
make vm-up
```

Expected: one long ID (the container) is printed and the command ends without errors. This target does several things: it runs the container with the `--privileged` option (systemd needs it), creates an SSH key named `~/.ssh/mlops_vm` (only the first time), puts the public key inside the VM, and removes the old VM key from `known_hosts`. If the VM is brand new, you may also see a line like `# Host [127.0.0.1]:2223 found: line 1`; that is normal.

Wait a few seconds (systemd needs about 4 seconds to come up) and log in to the VM:

```bash
make vm-ssh
```

Expected: the first time, a warning like `Warning: Permanently added '[127.0.0.1]:2223' (ED25519) to the list of known hosts.` and then a prompt like `ubuntu@mlops-vm:~$`. **From this moment you are inside the VM.** If you got `Permission denied (publickey)`, see the troubleshooting table.

Inside the VM, run these three commands:

```bash
hostname
```

Expected: `mlops-vm`

```bash
whoami
```

Expected: `ubuntu`

```bash
systemctl is-system-running
```

Expected: `running` (if it says `starting`, run it again a few seconds later)

Leave the VM:

```bash
exit
```

Now the prompt is your laptop's again. The VM keeps running in the background.

## Step 2 — Ansible: inventory and the first commands (15 min)

Add Ansible to the project as a development library (it is installed on your laptop; nothing is installed inside the VM):

```bash
uv add --dev ansible-core==2.21.4
```

Expected: about 5 seconds, and `uv.lock` and `pyproject.toml` change.

```bash
uv run ansible --version
```

Expected: the first line is `ansible [core 2.21.4]`

Copy the `deploy/` folder:

```bash
cp -r $K/deploy .
```

Open and read two small files. The first is the list of servers:

```bash
cat deploy/inventory.ini
```

Expected: a group `[api]` and a line `mlops-vm ansible_host=127.0.0.1 ansible_port=2223`. It means "the server `mlops-vm` is in the group `api`, and we connect to it with SSH through port 2223 of the laptop".

```bash
cat deploy/ansible.cfg
```

Expected: the user `ubuntu`, the key `~/.ssh/mlops_vm` and the Python path `/usr/bin/python3`. (Explained in [CODE.md](CODE.md).)

From now on we run the Ansible commands from inside the `deploy` folder, because Ansible reads `ansible.cfg` from the current folder:

```bash
cd deploy
```

The first **ad-hoc** command: "can you connect to all the servers?"

```bash
uv run ansible all -m ping
```

Expected:

```
mlops-vm | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

This `ping` is not the ICMP kind; it is a module, and it means "SSH worked and Python is on the server".

Run one command on the `api` group:

```bash
uv run ansible api -a "uptime"
```

Expected (your numbers differ):

```
mlops-vm | CHANGED | rc=0 >>
 14:52:02 up 1 day, 12:01,  0 user,  load average: 0.23, 0.49, 0.42
```

**Look at the uptime number.** In our example it was "more than a day", even though the VM was just created! The reason: this VM is a container and it **shares the kernel with the host**; `uptime` shows how long the Docker host has been running, not the VM itself. On a real VM (Multipass or VirtualBox) the number would be a few minutes. This is one of the differences between a container and a VM. For our work (systemd, SSH, Nginx, Ansible) it makes no difference.

Look at the structure of the inventory:

```bash
uv run ansible-inventory --graph
```

Expected:

```
@all:
  |--@ungrouped:
  |--@api:
  |  |--mlops-vm
```

Now check the playbook without running it. First, check that the YAML is valid:

```bash
uv run ansible-playbook deploy.yml --syntax-check
```

Expected: `playbook: deploy.yml`

```bash
uv run ansible-playbook deploy.yml --list-tasks
```

Expected: the title `play #1 (api): Deploy the churn API` and under it a list of 16 tasks. This list is the "map" of the work; nothing on the VM has changed yet.

Go back to the project root:

```bash
cd ..
```

## Step 3 — The first deployment (20 min)

### What does the playbook do?

The file `deploy/deploy.yml` does these things on the VM, in order (every task is explained fully in [CODE.md](CODE.md)):

| Stage | What it does |
| --- | --- |
| Packages | Makes sure `python3-venv`, `nginx` and `logrotate` are installed |
| User and folders | A system user `churn` (with no login shell) and the folders `/opt/churn-api`, `/var/log/churn-api`, `/etc/churn-api` |
| Libraries | Copies the `requirements.txt` file and installs it into a virtualenv on the VM |
| Application | Copies and installs the wheel file of the application (only if it changed) |
| Settings | Fills in four templates: the config file (MLflow address and model), the systemd service unit, logrotate, the Nginx site |
| Services | Enables (`enabled`) and starts (`started`) `churn-api` and `nginx` |
| Handlers | If a setting changed, restarts `churn-api` and reloads Nginx |
| At the end | Calls `http://127.0.0.1/ready` from inside the VM, up to 20 times every 3 seconds, until it gets a 200 answer |

The `dist/` folder and `deploy/requirements.txt` are created by `make release` and must not go into Git. Add them to `.gitignore`:

```bash
printf 'dist/\ndeploy/requirements.txt\n' >> .gitignore
```

Now deploy everything with one command:

```bash
make deploy
```

This target first runs `make release` (it builds the wheel of the application with `uv build` and the locked list of libraries with `uv export`), and then runs the playbook.

Expected: **the first time it takes about 2 minutes and 10 to 25 seconds**, because the library-install task downloads about 90 packages from PyPI **inside the VM**; so the VM needs internet (or the course PyPI mirror). Be patient. First `make release` prints:

```
Successfully built dist/churn-0.1.0-py3-none-any.whl
```

(The warning `build_system.requires = ["uv-build...` is harmless.) Then the tasks come one by one. The first time, most of them are `changed`. One important note: near the end you see a red line like this, and it is **not an error**:

```
FAILED - RETRYING: [mlops-vm]: The API is ready behind Nginx (19 retries left).
```

It means the API was still loading the model, so Ansible waited 3 seconds and asked again. After that `ok` comes, and the debug line:

```
"msg": "ready: {'status': 'ready', 'model_version': '2'}"
```

(Your `model_version` is the version of your own `@champion`.) And at the end the **run summary**:

```
PLAY RECAP *********************************************************************
mlops-vm : ok=19 changed=15 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0
```

The number `failed=0` is the most important thing. `changed=15` means 15 tasks changed something.

Now, from your laptop, call the service from outside the VM (port 8090, which reaches port 80 inside the VM, that is Nginx):

```bash
curl -s localhost:8090/health
```

Expected: `{"status":"ok"}`

```bash
curl -s localhost:8090/ready
```

Expected (the version number differs on your machine): `{"status":"ready","model_version":"2"}`

```bash
curl -s -X POST localhost:8090/predict -H 'Content-Type: application/json' -d @examples/customer.json
```

Expected:

```
{"churn_probability":0.9032,"churn":true,"threshold":0.5,"model_version":"2"}
```

The same number, 0.9032, from Sessions 8 and 9. Now let us prove that Nginx gives the answer, not uvicorn itself:

```bash
curl -sI localhost:8090/health | grep -i server
```

Expected: `Server: nginx/1.24.0 (Ubuntu)`

So the path of a request is: laptop (port 8090) to Docker to Nginx on port 80 to uvicorn on `127.0.0.1:8000` inside the VM. Port 8000 is not visible from outside the VM at all, and that is on purpose.

## Step 4 — Idempotency and the Runbook (15 min)

### Run it again

Run the same command again, without changing anything:

```bash
make deploy
```

Expected: this time it takes only about 12 seconds, and the summary is something like this:

```
mlops-vm : ok=16 changed=0 unreachable=0 failed=0 skipped=1 rescued=0 ignored=0
```

`changed=0` means **idempotent**: Ansible checked the state, saw that everything is already as it should be, and touched nothing. (`skipped=1` is the wheel-install task, which was skipped because the wheel did not change.) This property is why you can run the playbook any time without fear.

### Everyday jobs of an operator

Log in to the VM:

```bash
make vm-ssh
```

From here until `exit` you are inside the VM. The service status:

```bash
systemctl status churn-api --no-pager
```

Expected (the time and the PID differ):

```
● churn-api.service - Churn prediction API (uvicorn)
     Loaded: loaded (/etc/systemd/system/churn-api.service; enabled; preset: enabled)
     Active: active (running) since Fri 2026-10-23 14:47:44 UTC; 21s ago
   Main PID: 1073 (uvicorn)
      Tasks: 16 (limit: 9564)
     Memory: 166.1M (peak: 166.8M)
        CPU: 2.675s
     CGroup: /system.slice/churn-api.service
             └─1073 /opt/churn-api/venv/bin/python3 /opt/churn-api/venv/bin/uvicorn churn.api:app --host 127.0.0.1 --port 8000 --no-access-log
```

Two important words: `enabled` means it starts by itself after a reboot, and `active (running)` means it is running right now.

```bash
systemctl is-active churn-api nginx
```

Expected: two `active` lines (one for each service)

The systemd log:

```bash
journalctl -u churn-api --no-pager -n 5
```

Expected (the last five lines; here you only see systemd's own lines, like `Started churn-api.service - Churn prediction API (uvicorn).`). The application's own log is somewhere else:

```bash
sudo tail -n 4 /var/log/churn-api/api.log
```

Expected (the last four lines; the times and the `run_id` differ). Something like these:

```
{"ts": "2026-10-23 14:42:43,615", "level": "INFO", "event": "model_loaded", "uri": "models:/churn@champion", "name": "churn", "version": "2", "run_id": "e2838a552ddc4327a27997abaae43deb", "seconds": 0.53}
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
{"ts": "...", "level": "INFO", "event": "request", "method": "GET", "path": "/ready", "status": 200, "ms": 1.0}
```

The reason the application log is not in `journalctl`: in the unit we wrote `StandardOutput=append:/var/log/churn-api/api.log`, which means "send the output straight to the file".

The Nginx access log (one line per request):

```bash
sudo tail -n 2 /var/log/nginx/churn-api.access.log
```

Expected (example): lines like `"GET /ready HTTP/1.1" 200 38`. On a brand-new VM you may also see a line with code `502` above the `200`: that happened when Ansible asked before the API was up.

Look at the service's config file (owner root, group churn, and read-only for others):

```bash
ls -l /etc/churn-api/churn-api.env
```

Expected: `-rw-r----- 1 root churn 255 ...` (the day and time differ)

### Restart and the short 502

```bash
sudo systemctl restart churn-api
```

Right after it, look at the response code (before a few seconds pass):

```bash
curl -s -o /dev/null -w "%{http_code}\n" localhost/ready
```

Expected: probably `502`. It means Nginx is alive but the program behind it is not up yet. After about 3 seconds, run it again:

```bash
curl -s -o /dev/null -w "%{http_code}\n" localhost/ready
```

Expected: `200`. This short 502 after every restart is **normal**; only look at the log if it lasts more than a few seconds.

### A sudden crash (crash test)

Now let us kill the program by force (`kill -9`) and see what systemd does:

```bash
sudo kill -9 $(systemctl show churn-api -p MainPID --value)
```

Right away:

```bash
systemctl is-active churn-api
```

Expected: `activating` (it means systemd wants to bring it up again; this is because of `Restart=on-failure` and `RestartSec=3`)

```bash
systemctl show churn-api -p NRestarts
```

Expected: `NRestarts=1`. If you ran it very fast and still see `NRestarts=0`, wait a few seconds and run it again (systemd starts it again after 3 seconds, `RestartSec=3`). About 5 seconds later run `curl -s localhost/ready` again; it should return `{"status":"ready",...}`. The service healed itself, without any action from you.

### Log rotation

```bash
sudo logrotate -f /etc/logrotate.d/churn-api
```

(`-f` means "right now, do not wait until tomorrow".) Look at the files:

```bash
ls -l /var/log/churn-api/
```

Expected: the file `api.log` with a size of **0** bytes and a new file `api.log.1` that holds the previous log (your size differs; in the example it was 1067 bytes). The `.1` file is deliberately not compressed yet (`delaycompress`); it is compressed the next time.

Leave the VM:

```bash
exit
```

### Write RUNBOOK.md

A **runbook** is a document that lets your colleague keep the service running when you are not available. In the project root, create the file `RUNBOOK.md` with an editor and put this skeleton in it. Fill in the `...` places **yourself**, using the same commands you just ran:

```markdown
# Runbook: churn-api

## 1. Service overview
- What it does: ...
- Where it runs: VM `mlops-vm`, systemd unit `churn-api`, behind Nginx on port 80
- Depends on: MLflow at ... (what happens if it is down?)
- Files: app in ..., settings in ..., logs in ...

## 2. Start, stop, restart
- Start: ...
- Stop: ...
- Restart: ... (a short 502 right after is normal for about 3 s)

## 3. Check health
- Is it running? ...
- Is it ready (model loaded)? ...
- Which model version is served? ...

## 4. Logs
- App log: ...
- Nginx access log: ...
- systemd messages: ...
- Rotation: ...

## 5. Rollback
- Roll back the model to an older version: ...
- Roll forward again: ...
- How to verify: ...

## 6. Who to call
- Owner: ...
- Escalation: ...
```

Fill in section 5 after Step 5. Keep the document short: its reader is tired and in a hurry.

## Step 5 — Rollback practice and finish (15 min)

The scenario: version 2 of the model has a problem, and we want to go back to version 1 **quickly**. First a **dry run**: let us see what Ansible would change, without changing anything.

```bash
cd deploy && uv run ansible-playbook deploy.yml --check --diff -e model_uri=models:/churn/1
```

Expected: in the middle of the output you see the difference in the config file:

```
--- before: /etc/churn-api/churn-api.env
+++ after: .../churn-api.env.j2
-MODEL_URI=models:/churn@champion
+MODEL_URI=models:/churn/1
```

and a summary like `ok=15 changed=3 ... skipped=3`. The three `changed` are: the config file, the handler, and one library-install task (`Libraries are installed ...`). That library-install task **always** shows `changed` in `--check` mode; this is a limitation of Ansible itself for pip with a requirements file (it cannot know without installing whether anything is needed). The real change is the config file. In this run, nothing on the VM changed.

Go back to the root:

```bash
cd ..
```

Now the real rollback:

```bash
make rollback VERSION=1
```

Expected: about 15 seconds. Two tasks become `changed`: the config file and `RUNNING HANDLER [Restart churn-api]`. At the end: `"msg": "ready: {'status': 'ready', 'model_version': '1'}"` and the summary `ok=17 changed=2 ... failed=0`.

```bash
curl -s localhost:8090/ready
```

Expected: `{"status":"ready","model_version":"1"}`

The service now serves version 1. To "roll forward", go back to `@champion` (the normal `make deploy`):

```bash
make deploy
```

```bash
curl -s localhost:8090/ready
```

Expected: `{"status":"ready","model_version":"2"}` (or whatever version your `@champion` is)

Now fill in section 5 of the `RUNBOOK.md` file, then commit:

```bash
git status --short
```

Expected: `.gitignore`, `Makefile`, `pyproject.toml`, `uv.lock` with `M`, and `deploy/` and `RUNBOOK.md` with `??`. (The `dist/` folder and `deploy/requirements.txt` must not appear.)

```bash
git add .gitignore Makefile deploy pyproject.toml uv.lock RUNBOOK.md && git commit -m "feat: deploy to a VM with Ansible (systemd + Nginx)"
```

```bash
git status --short
```

Expected: empty.

```bash
git push -u origin feature/vm-deploy
```

In Gitea (`http://localhost:3000`), create a Pull Request for the branch `feature/vm-deploy` and write this in the description:

```
Deploy the inference API to a VM with Ansible.
Practice VM = Ubuntu 24.04 container with systemd and SSH (make vm-image, vm-up).
Playbook: venv + wheel, systemd unit (Restart=on-failure), Nginx reverse proxy, logrotate; idempotent.
Makefile: vm-image, vm-up, vm-ssh, release, deploy, rollback.
RUNBOOK.md: start/stop, health, logs, rollback.
```

Review and merge it, then:

```bash
git switch main && git pull
```

```bash
git tag -a v0.8.0 -m "Session 10: deploy on a VM with Ansible"
```

```bash
git push origin v0.8.0
```

---

## Final check

The VM and the service must be running (`docker ps --filter name=mlops-vm` and `curl -s localhost:8090/ready`). MLflow must be running too. Then:

```bash
~/mlops-lab/scripts/verify.sh s10
```

Expected: every line is `[PASS]`. If a line says `[FAIL]`, its text tells you what is missing; see the troubleshooting table. Send the output to the instructor together with your homework.

## Definition of Done

- [ ] The branch `feature/vm-deploy` was created and merged into `main` with a Pull Request
- [ ] You ran `make vm-up` and could log in to the VM with `make vm-ssh` (`hostname` is `mlops-vm`)
- [ ] `uv run ansible all -m ping` answered `pong`
- [ ] `make deploy` finished without errors the first time (`failed=0`) and gave `changed=0` the second time
- [ ] `curl localhost:8090/ready` answered `ready` and the `Server` header was `nginx`
- [ ] You can explain why `uptime` in our VM showed the time of the Docker host
- [ ] You ran `kill -9` and saw the service come back up by itself
- [ ] `make rollback VERSION=1` moved the service to version 1, and `make deploy` brought it back to `@champion`
- [ ] The `RUNBOOK.md` file was filled in with all six sections and committed
- [ ] The tag `v0.8.0` is on `main` and pushed
- [ ] `~/mlops-lab/scripts/verify.sh s10` reported `PASS` for all checks

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| In `make deploy`, the library-install task fails with `Failed to import the required Python library (packaging)` | The VM was built from an old image that does not have the `python3-packaging` package | Rebuild the image: `docker rm -f mlops-vm`, then `make vm-image`, `make vm-up` and `make deploy` again (the current `vm/Dockerfile` has this package) |
| Inside the VM: `systemctl status churn-api` says `Failed to connect to bus: No such file or directory` | An old image without the `dbus` package | The same fix as above: build a new image and recreate the VM. (It works with `sudo`, but in a correct VM it should work without `sudo` too) |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` or `Host key verification failed` | You recreated the VM and the host key is new | `make vm-up` removes the old key. By hand: `ssh-keygen -R "[127.0.0.1]:2223"` |
| `docker run`: `port is already allocated` or `address already in use` for 2223 or 8090 | Another program holds that port | Look at `docker ps --filter publish=2223` and `docker ps --filter publish=8090`. If it is the old `mlops-vm` itself: `docker rm -f mlops-vm`. If it is another program, close it, or give other ports: `make vm-up VM_SSH_PORT=2224 VM_HTTP_PORT=8091` (pass the same values to `deploy` and `vm-ssh` too) |
| `docker: Error response from daemon: Conflict. The container name "/mlops-vm" is already in use` | The previous VM is still there (even if stopped) | `docker rm -f mlops-vm`, then `make vm-up` again. Write the **full name** |
| `Permission denied (publickey)` | The key did not reach the VM | Run again the four lines `docker cp ... authorized_keys` and `docker exec ... chown` from the `vm-up` target; simpler: `docker rm -f mlops-vm` and `make vm-up`. Make sure both `~/.ssh/mlops_vm` and `~/.ssh/mlops_vm.pub` exist |
| `ansible all -m ping`: `UNREACHABLE` and `Connection refused` | The VM is not up yet, or you did not run it from the `deploy` folder (`ansible.cfg` is not read) | Wait a few seconds; `docker ps --filter name=mlops-vm` must show `Up`; make sure `pwd` ends with `deploy` |
| `make deploy` fails in the task "The API is ready behind Nginx" after about 1 minute with `Status code was 503` | MLflow is stopped, or `mlflow_uri` is wrong (inside the VM, `localhost` means the VM itself, not the laptop) | `curl -s http://localhost:5050/health` must print `OK`. The address inside the network must be `http://mlflow:5000` (the default value). See the exact cause in the log: `make vm-ssh` and `sudo tail -n 20 /var/log/churn-api/api.log` (look for `model_load_failed`). After you fix it, run `make deploy` again |
| The library-install task is very slow or gives a download error | The VM cannot reach the internet or the course PyPI mirror | The first time, it is normal to take 2 minutes or more. If it stopped, check the host's internet; in class, ask the instructor which course mirror to use. Run `make deploy` again (it continues) |
| `502 Bad Gateway` for a few seconds after a restart or a deploy | Nginx is up, but the program is still loading the model | Normal; wait about 3 seconds. If it lasts longer: `sudo tail -n 20 /var/log/churn-api/api.log` inside the VM |
| `make rollback` fails right at the start with an error about the wheel file (`dist/churn-*.whl`) | The wheel was not built, because `rollback` does not run `release` itself | Run `make release` (or `make deploy`) once, then `make rollback VERSION=1` again |
| `make: *** No rule to make target 'vm-up'` | The Session 9 Makefile was not replaced yet | Run `cp $K/Makefile .` from Step 1 |
| `Cannot connect to the Docker daemon` | Docker is not running | macOS: start Docker Desktop (or `colima start`). Ubuntu and WSL: `sudo systemctl start docker` |
| Windows: commands give strange errors or `ssh` is not found | You are using PowerShell | Run every command inside WSL Ubuntu; Docker must also be installed inside that same Ubuntu (Session 2), not Docker Desktop for Windows with PowerShell |
| `ansible-playbook`: `command not found` | Ansible was not added to the project, or you ran it without `uv run` | In the project root run `uv add --dev ansible-core==2.21.4` (Step 2) and run the commands with `uv run` |
| `warning: build_system.requires = ["uv-build...` | The `uv` version differs from the project's build tool | Harmless |
| `verify.sh s10` shows `FAIL` on one of the checks | The VM or the service is stopped, or a commit or tag is missing | Read the text of that line; check `docker ps --filter name=mlops-vm` and `curl -s localhost:8090/ready`, and finish the matching step |
| The tag `v0.8.0` is on an old commit (it was created before the merge) | You created the tag before `git switch main && git pull` | `git tag -d v0.8.0 && git push origin :refs/tags/v0.8.0`, then tag again on the updated `main` and push |

Keep the lab services (SeaweedFS, MLflow, the local registry) and do not run `docker compose down -v`. Keep the VM too: run `docker rm -f mlops-vm` only at the end of the course or when the instructor says so (it takes about 1GB of space). The homework is in [HOMEWORK.md](HOMEWORK.md).
