# Session 10 Code Walkthrough

In Session 9 we put the service in an image. In this session we deploy the same service on a **VM**, but not by hand: an **Ansible playbook** does all the work. The Python code of the application does not change; this session has "deployment" files.

The files of this session:

- The `vm/Dockerfile` file: the image of the practice "VM" (Ubuntu with systemd and SSH).
- The `deploy/ansible.cfg` file: the Ansible settings for this folder.
- The `deploy/inventory.ini` file: the list of servers.
- The `deploy/deploy.yml` file: the deployment playbook. It is the most important file of this session.
- Four templates in `deploy/templates/`: the config file, the service unit, logrotate and the Nginx site.
- The `Makefile` file: the new variables and targets for the VM, deployment and rollback.
- The `preflight.sh` file: a readiness check before class (it is not teaching code and is not explained here).

How it connects to other sessions: the application is the same `churn.api:app` from Session 8. This time, instead of the image from Session 9, a **wheel** (a Python package) and a list of libraries are installed on the VM. The model is still not inside the application; it is downloaded from MLflow (Session 7) when the service starts.

The comments inside the files are short; this file explains everything in more detail.

---

## Basic idea: desired state

A `bash` script says "run these commands in order". An Ansible playbook says "the server must be in this state". For example, the task that installs `nginx` does not say "install"; it says `state: present` ("be there"). If Nginx is there, Ansible does nothing and reports `ok`. If it is not there, it installs it and reports `changed`. This is why running it again is safe (**idempotency**).

```text
Your laptop                             VM (container)
  uv run ansible-playbook  --- SSH -->  python3 on the VM runs the module
  deploy.yml                            -> result: ok / changed / failed
  inventory.ini (where)                 systemd + Nginx + the application
  templates/*.j2 (which settings)
```

---

## The `vm/Dockerfile` file

**What the file does:** It builds the image of the practice "VM": Ubuntu 24.04 with systemd and SSH, which behaves like a small server. Ansible logs in to it over SSH and manages the systemd services.

**Run it:**

```bash
make vm-image
```

An honest reminder: this is a **container**, not a real VM. It shares the kernel with the host (this is why `uptime` shows the number of the Docker host). But for our work it behaves like a VM.

```dockerfile
FROM ubuntu:24.04
```

We start from the official Ubuntu 24.04 image (the full version, not `slim`).

```dockerfile
ENV DEBIAN_FRONTEND=noninteractive
```

When `apt` installs things, it does not ask questions (during `docker build` nobody is there to answer).

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends systemd systemd-sysv dbus openssh-server sudo \
      python3 python3-venv python3-packaging ca-certificates curl nginx logrotate \
 && apt-get clean && rm -rf /var/lib/apt/lists/*
```

One `RUN` that does several jobs (they are joined with `&&` so only one layer is created) and installs the needed packages:

| Package | Why it is needed |
|---|---|
| `systemd`, `systemd-sysv` | The service manager; `systemctl` does not work without it |
| `dbus` | systemd needs it for the commands of a normal user (`systemctl status` without `sudo`). Without this package you get the message `Failed to connect to bus` |
| `openssh-server` | So that Ansible can log in over SSH |
| `sudo` | The user `ubuntu` does administration jobs with it |
| `python3`, `python3-venv` | Ansible needs Python on the server; and the application runs in a virtualenv |
| `python3-packaging` | The `pip` module of Ansible needs it. Without it, the library-install task fails with the message `Failed to import the required Python library (packaging)` |
| `ca-certificates`, `curl` | Secure HTTPS connections (for pip) and a test tool (`curl`) inside the VM |
| `nginx`, `logrotate` | The reverse proxy and the log rotation (they are already in the image, so the `apt` task does not need the internet) |

The option `--no-install-recommends` does not install the "recommended" packages, so the image is smaller. The last two commands (`apt-get clean` and removing `/var/lib/apt/lists`) delete the temporary files of `apt`.

```dockerfile
RUN echo "ubuntu ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/ubuntu && chmod 440 /etc/sudoers.d/ubuntu \
 && mkdir -p /home/ubuntu/.ssh && chmod 700 /home/ubuntu/.ssh && chown ubuntu:ubuntu /home/ubuntu/.ssh \
 && systemctl enable ssh \
 && systemctl disable nginx
```

Four jobs:

- The user `ubuntu` is already in the Ubuntu image. We give it `sudo` without a password, like cloud machines. Ansible uses it with `become: true`.
- The `~/.ssh` folder is created with permission `700` (only the user itself); `make vm-up` puts the public key in it later.
- `systemctl enable ssh`: SSH starts automatically when the VM boots.
- `systemctl disable nginx`: Nginx does not start by itself when it is installed; the playbook starts it after it puts the right config in place. (Otherwise Nginx would come up with its default site.)

```dockerfile
EXPOSE 22 80
```

A note for the reader: this image listens on ports 22 (SSH) and 80 (Nginx). (The real port is opened by `-p` in `docker run`.)

```dockerfile
STOPSIGNAL SIGRTMIN+3
```

The signal that `docker stop` sends. systemd shuts down cleanly only with this signal.

```dockerfile
CMD ["/sbin/init"]
```

The run command: instead of one program, `init` itself (that is, systemd) becomes the main process of the container and starts the other services, just like the boot of a machine.

Note: to run it, the container must be started with `--privileged` (it is in the `vm-up` target); systemd needs access to cgroups. In a classroom this is fine, but on a real server be careful with this option.

---

## The `deploy/ansible.cfg` file

**What the file does:** The default Ansible settings for this folder. Ansible reads this file from the **current folder**, which is why we run its commands from inside `deploy/`.

```ini
[defaults]
inventory = inventory.ini
remote_user = ubuntu
private_key_file = ~/.ssh/mlops_vm
interpreter_python = /usr/bin/python3
stdout_callback = default
retry_files_enabled = False
```

| Setting | Meaning |
|---|---|
| `inventory` | Which file is the list of servers (so you do not need `-i` in every command) |
| `remote_user` | Which user to SSH in as on the server |
| `private_key_file` | The private SSH key (created by `make vm-up`) |
| `interpreter_python` | Sets the Python of the server. Without it Ansible guesses and prints a warning |
| `stdout_callback = default` | The normal output format |
| `retry_files_enabled = False` | Do not create a `.retry` file after a failure (do not clutter the folder) |

```ini
[ssh_connection]
ssh_args = -o StrictHostKeyChecking=accept-new -o ControlMaster=auto -o ControlPersist=60s
```

Options passed to `ssh`:

- `StrictHostKeyChecking=accept-new`: accept the key of a new host the first time (without asking), but refuse it if it **changes** later. This is permanent security without the first-time hassle.
- `ControlMaster=auto` and `ControlPersist=60s`: keep the SSH connection open for 60 seconds and reuse it for the next tasks. Without it, a new connection is opened for every task and the playbook is slow.

---

## The `deploy/inventory.ini` file

**What the file does:** It tells Ansible which servers to manage.

```ini
[api]
mlops-vm ansible_host=127.0.0.1 ansible_port=2223
```

- `[api]`: the name of a **group**. In the playbook we refer to all the servers of this group with `hosts: api`.
- `mlops-vm`: the name of the server in Ansible (just a label).
- `ansible_host=127.0.0.1`: the real address for SSH. Our VM is on this same laptop.
- `ansible_port=2223`: the port that Docker opened for SSH (`-p 127.0.0.1:2223:22`).

For a real VM (for example Multipass), only this line changes: the IP address and port 22. The playbook itself is not touched; keeping "where" separate from "what" is exactly this.

---

## The `deploy/deploy.yml` file

**What the file does:** The main playbook. It has one **play** that runs on the `api` group and brings the VM to the desired state.

**Run it:**

```bash
make deploy
```

which is the same as `cd deploy && uv run ansible-playbook deploy.yml ...` (after `make release`).

### The play header and the variables

```yaml
- name: Deploy the churn API
  hosts: api
  become: true
```

- `name`: the name of the play; you see it in the output.
- `hosts: api`: run on the `api` group from the inventory.
- `become: true`: the tasks run with `sudo` (installing packages and creating files in `/etc` need root).

```yaml
  vars:
    app_dir: /opt/churn-api
    api_port: 8000
    mlflow_uri: http://mlflow:5000
    model_uri: models:/churn@champion
    wheel: "{{ lookup('ansible.builtin.fileglob', '../dist/churn-*.whl', wantlist=True) | first }}"
```

| Variable | Meaning |
|---|---|
| `app_dir` | The application folder on the VM |
| `api_port` | The internal port of uvicorn (only on `127.0.0.1`) |
| `mlflow_uri` | The MLflow address **as the VM sees it**. Like in Session 9, it is the service name and the internal port of the Docker network, not `localhost:5050`, because `localhost` inside the VM means the VM itself |
| `model_uri` | Which model to serve: `models:/churn@champion` or a specific version such as `models:/churn/1` |
| `wheel` | The path of the wheel file that `make release` built. `fileglob` finds the files matching the pattern on the **laptop**, and `first` takes the first one |

Any variable can be **overridden** from the command line with `-e` (for example `-e model_uri=models:/churn/1`); this is what a rollback is.

### The tasks

Every task has a `name` and calls a **module**. The parameters of the module come under it.

**1. Packages**

```yaml
    - name: Packages are installed
      ansible.builtin.apt:
        name: [python3-venv, nginx, logrotate]
        state: present
```

The `apt` module: makes sure the three packages are installed (`present`). In our image they are already installed, so the task is `ok` and no internet is needed. On a bare server, this same task would install them.

**2. The service user**

```yaml
    - name: Service user exists (no login shell)
      ansible.builtin.user:
        name: churn
        system: true
        shell: /usr/sbin/nologin
        create_home: false
```

The `user` module: creates a system user named `churn`. `nologin` means nobody can log in with it; it is only for running the service. This is the principle of "least privilege": the service does not run as root (like the `app` user in Session 9). `create_home: false` means it does not create a home folder.

**3. Folders**

```yaml
    - name: Folders exist
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        owner: churn
        group: churn
        mode: "0755"
      loop: ["{{ app_dir }}", /var/log/churn-api, /etc/churn-api]
```

The `file` module with `state: directory`: creates three folders (application, log, settings) owned by `churn`. `loop` repeats this same task for each member of the list, and the current value is in `item`. Permission `0755` means the owner can write and everyone else can only read.

**4. The requirements file**

```yaml
    - name: Requirements file is copied
      ansible.builtin.copy:
        src: requirements.txt
        dest: "{{ app_dir }}/requirements.txt"
        mode: "0644"
```

The `copy` module: takes the file `deploy/requirements.txt` (built by `make release`) from the laptop to the VM. This file is the locked list of about 90 libraries with exact versions (from `uv.lock`). If the content is the same, the task is `ok`.

**5. Install the libraries**

```yaml
    - name: Libraries are installed in the virtual environment
      ansible.builtin.pip:
        requirements: "{{ app_dir }}/requirements.txt"
        virtualenv: "{{ app_dir }}/venv"
        virtualenv_command: python3 -m venv
```

The `pip` module: installs all the libraries inside a virtualenv at `/opt/churn-api/venv` (it creates it if it is not there). This task is the longest the first time (about two minutes, because about 90 packages are downloaded from PyPI). `virtualenv_command: python3 -m venv` means use Python's own `venv`, not a separate tool.

**6. Copy the wheel**

```yaml
    - name: App wheel is copied
      ansible.builtin.copy:
        src: "{{ wheel }}"
        dest: "{{ app_dir }}/{{ wheel | basename }}"
        mode: "0644"
      register: wheel_copy
```

The wheel is the package of our own code. `register: wheel_copy` saves the result of this task in a variable (for example `wheel_copy.changed`). `wheel | basename` takes only the file name out of the path. Because the wheel is reproducible (identical byte for byte), if the code has not changed this task is `ok` too.

**7. Install the wheel (conditional)**

```yaml
    - name: Our app is installed from the wheel (only when the wheel changed)
      ansible.builtin.pip:
        name: "{{ app_dir }}/{{ wheel | basename }}"
        virtualenv: "{{ app_dir }}/venv"
        extra_args: --no-deps --force-reinstall
      when: wheel_copy.changed
      notify: Restart churn-api
```

- `when: wheel_copy.changed`: install only if the wheel is new; otherwise `skipping`. (This is why you see `skipped=1` in the second run.)
- `--no-deps`: do not install the libraries again (they are already installed). `--force-reinstall`: install again even if the version number is the same (`0.1.0`), because the code has changed.
- `notify`: if this task became `changed`, call the handler `Restart churn-api` (explained below).

**8. The settings file**

```yaml
    - name: Settings file (model, MLflow address)
      ansible.builtin.template:
        src: templates/churn-api.env.j2
        dest: /etc/churn-api/churn-api.env
        owner: root
        group: churn
        mode: "0640"
      notify: Restart churn-api
```

The `template` module: fills in the Jinja2 template on the laptop and puts the result on the VM. Owner `root`, group `churn` and permission `0640` mean only root can write, the service can read, and nobody else has any access. (The content of the settings may include secrets; this is the good rule.) When the model or the address changes, the file changes and the service is restarted.

**9. The systemd service unit**

```yaml
    - name: systemd unit
      ansible.builtin.template:
        src: templates/churn-api.service.j2
        dest: /etc/systemd/system/churn-api.service
        mode: "0644"
      notify: Restart churn-api
```

It puts the unit file in `/etc/systemd/system/`, the place where systemd reads the services of the system administrator.

**10. Log rotation**

```yaml
    - name: Log rotation for the API log
      ansible.builtin.template:
        src: templates/churn-api.logrotate.j2
        dest: /etc/logrotate.d/churn-api
        mode: "0644"
```

It puts the `logrotate` settings in place. This tool runs by itself once a day (through the system scheduler), so no restart is needed.

**11 to 13. Nginx**

```yaml
    - name: Nginx site (reverse proxy on port 80)
      ansible.builtin.template:
        src: templates/nginx-churn-api.conf.j2
        dest: /etc/nginx/sites-available/churn-api
        mode: "0644"
      notify: Reload nginx

    - name: Nginx site is enabled, the default site is not
      ansible.builtin.file:
        src: /etc/nginx/sites-available/churn-api
        dest: /etc/nginx/sites-enabled/churn-api
        state: link
      notify: Reload nginx

    - name: Default Nginx site is removed
      ansible.builtin.file:
        path: /etc/nginx/sites-enabled/default
        state: absent
      notify: Reload nginx
```

On Debian/Ubuntu the settings are kept in `sites-available`, and Nginx reads only the ones that have a **symbolic link** (symlink) in `sites-enabled`. Three tasks:

1. It puts our site in `sites-available`.
2. With `state: link` it creates its link in `sites-enabled`.
3. It removes the default Nginx site with `state: absent`, because it listens on the same port 80 and would clash with our site.

All three have `notify: Reload nginx`.

**14. Enable and start the services**

```yaml
    - name: Services are enabled and running
      ansible.builtin.systemd_service:
        name: "{{ item }}"
        enabled: true
        state: started
        daemon_reload: true
      loop: [churn-api, nginx]
```

The `systemd_service` module:

- `enabled: true`: start automatically after a reboot.
- `state: started`: be running right now (do nothing if it is already running).
- `daemon_reload: true`: systemd re-reads the unit files (needed because we just put the unit in place).

In the first run this task is `changed` twice (once per service); in later runs it is `ok`.

### Handlers

```yaml
  handlers:
    - name: Restart churn-api
      ansible.builtin.systemd_service:
        name: churn-api
        state: restarted
        daemon_reload: true

    - name: Reload nginx
      ansible.builtin.systemd_service:
        name: nginx
        state: reloaded
```

A **handler** is a task that runs only when a task with `notify` has called it (that is, something was `changed`). Its properties:

- They run at the end, after all the tasks, and even if ten tasks call one, it runs only **once**.
- `Restart churn-api` runs the first time and when the model, the settings or the code change, and never in a run with no changes.
- `Reload nginx` only re-reads the settings and does not drop connections (lighter than a restart).

### post_tasks

```yaml
  post_tasks:
    - name: The API is ready behind Nginx
      ansible.builtin.uri:
        url: http://127.0.0.1/ready
        return_content: true
      register: ready
      retries: 20
      delay: 3
      until: ready.status == 200
```

It runs after the handlers. The `uri` module calls the `/ready` address (port 80, that is, behind Nginx) from **inside the VM**. `until: ready.status == 200` means repeat until you get a 200 answer; `retries: 20` and `delay: 3` mean at most 20 times with 3 seconds between them (one minute). If it never becomes 200, **the whole deployment fails**; this is the "smoke test". This is why a wrong MLflow address (answer `503`) is caught at this point, and not when a user complains. The red `FAILED - RETRYING` line normally only means the application is still loading the model.

```yaml
    - name: Show the served model version
      ansible.builtin.debug:
        msg: "ready: {{ ready.json }}"
      when: not ansible_check_mode   # --check does not call the API
```

It prints the model version that the service serves. The condition `when: not ansible_check_mode` is needed: in `--check` mode no request is sent, so `ready.json` does not exist, and without this condition the dry run would stop with an error.

---

## The template `deploy/templates/churn-api.env.j2`

**What the file does:** The environment settings file of the service. The `.j2` (Jinja2) templates are normal text where the `{{ ... }}` places are filled with the value of a variable.

```jinja
MLFLOW_TRACKING_URI={{ mlflow_uri }}
MODEL_URI={{ model_uri }}
MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false
MLFLOW_ENABLE_ARTIFACTS_PROGRESS_BAR=false
MLFLOW_DISABLE_AGENT_HINT=1
```

- `MLFLOW_TRACKING_URI`: the MLflow address (from `mlflow_uri`).
- `MODEL_URI`: which model to load (from `model_uri`). This one line is what changes in a rollback.
- The last three lines are fixed: the same MLflow settings you know from Sessions 8 and 9. The first one fixes downloading artifacts through the server, the second turns off the progress bar so the log does not get crowded, and the third removes the extra hint message.

`systemd` reads the file with `EnvironmentFile=`: each `NAME=value` line becomes an environment variable for the application.

---

## The template `deploy/templates/churn-api.service.j2`

**What the file does:** The service unit: it tells systemd how to run and look after the application.

```ini
[Unit]
Description=Churn prediction API (uvicorn)
After=network-online.target
Wants=network-online.target
```

The `[Unit]` section: the description of the service (you see it in `systemctl status`), and `After`/`Wants` mean start after the network is ready (the application connects to MLflow when it starts).

```ini
[Service]
User=churn
Group=churn
WorkingDirectory={{ app_dir }}
EnvironmentFile=/etc/churn-api/churn-api.env
```

- `User` and `Group`: run as the user `churn`, not root.
- `WorkingDirectory`: the working folder.
- `EnvironmentFile`: read the environment variables from the settings file.

```ini
ExecStart={{ app_dir }}/venv/bin/uvicorn churn.api:app --host 127.0.0.1 --port {{ api_port }} --no-access-log
```

The run command. uvicorn is inside the virtualenv and listens **only on `127.0.0.1`**; that means it is not visible from outside the VM and the only way in is Nginx. (In Session 9 it was `0.0.0.0` inside the container, because Docker managed the port separately. Here that is not needed.) `--no-access-log` is the same as Session 8: the application writes its own JSON log.

```ini
StandardOutput=append:/var/log/churn-api/api.log
StandardError=append:/var/log/churn-api/api.log
```

The output and errors of the application are appended (`append`) to a file instead of going to `journalctl`. This is why `journalctl -u churn-api` shows only the messages of systemd itself (start, stop), and the application log is in this file. logrotate rotates this same file.

```ini
Restart=on-failure
RestartSec=3
```

If the application ends with an error or is killed, systemd starts it again after 3 seconds. (If you stop it on purpose with `systemctl stop`, it does not start again.) This is the property you saw in the crash test.

```ini
[Install]
WantedBy=multi-user.target
```

With `enable`, this service starts automatically in the normal boot mode (`multi-user.target`).

---

## The template `deploy/templates/churn-api.logrotate.j2`

**What the file does:** The log rotation rule; without it, the log file grows forever and fills the disk.

```text
/var/log/churn-api/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

| Option | Meaning |
|---|---|
| `daily` | Once every day |
| `rotate 7` | Keep seven old versions and delete older ones |
| `compress` | Compress the old versions |
| `delaycompress` | Compress the most recent version (`.1`) one round later (the application may still be writing) |
| `missingok` | Do not give an error if the log file is missing |
| `notifempty` | Do not rotate an empty log |
| `copytruncate` | Copy the log and empty the original file; the application keeps writing to the same file and no restart is needed |

A note about `copytruncate`: because systemd keeps the file open with `append`, this is the simplest way. (A few lines may be lost at the moment of the copy; that is acceptable for us.)

---

## The template `deploy/templates/nginx-churn-api.conf.j2`

**What the file does:** The Nginx settings as a **reverse proxy**: it receives requests on port 80 and gives them to uvicorn.

```nginx
server {
    listen 80 default_server;
    server_name _;
```

A "site" (`server`) that listens on port 80. `default_server` means any request (with any host name) reaches this site. `server_name _` is a name that never matches a real name, which means "any name".

```nginx
    access_log /var/log/nginx/churn-api.access.log;
    error_log  /var/log/nginx/churn-api.error.log;
```

Separate logs for this site: every request is one line in `access_log`, and errors (for example the application behind is not reachable) go to `error_log`. For troubleshooting we look here first.

```nginx
    location / {
        proxy_pass http://127.0.0.1:{{ api_port }};
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 30s;
    }
```

It sends all paths (`/`) to uvicorn:

- `proxy_pass`: the destination, that is `http://127.0.0.1:8000`.
- `proxy_set_header Host`: passes the original host name of the request to the application.
- `X-Forwarded-For`: puts the real IP address of the client in a header (otherwise the application would always see `127.0.0.1`, which is Nginx itself).
- `proxy_read_timeout 30s`: if the application does not answer in 30 seconds, cut the connection and return an error (504).

When the application behind is stopped or still starting, Nginx itself returns `502 Bad Gateway`. This is why you see a 502 for a few seconds after a restart.

---

## The `Makefile` file

**What the file does:** It is the same Makefile as in Session 9 (the targets from `data` to `push`) plus new variables and six new targets. Only the new part is explained.

```makefile
.PHONY: ... vm-image vm-up vm-ssh release deploy rollback
```

Six new names were added to the list of targets that are not file names.

```makefile
VM_NAME ?= mlops-vm
VM_IMAGE ?= mlops/practice-vm:24.04
VM_DIR ?= $(HOME)/mlops-lab/s10/vm
VM_SSH_PORT ?= 2223
VM_HTTP_PORT ?= 8090
VM_KEY ?= $(HOME)/.ssh/mlops_vm
KNOWN_HOSTS ?= $(HOME)/.ssh/known_hosts
```

The `?=` sign means "only if no value was given from outside" (for example `make vm-up VM_SSH_PORT=2224`).

| Variable | Meaning |
|---|---|
| `VM_NAME` | The container name and the host name of the VM |
| `VM_IMAGE` | The name and tag of the VM image |
| `VM_DIR` | The folder where `vm/Dockerfile` is (used to build the image) |
| `VM_SSH_PORT` | The laptop port that reaches SSH inside the VM |
| `VM_HTTP_PORT` | The laptop port that reaches Nginx inside the VM |
| `VM_KEY` | The path of the private SSH key (the public key is the same name with `.pub`) |
| `KNOWN_HOSTS` | The SSH known-hosts file |

```makefile
vm-image:
	docker build -t $(VM_IMAGE) $(VM_DIR)
```

The `vm-image` target: builds the image from `vm/Dockerfile`. The last argument is the build context folder.

```makefile
vm-up:
	docker run -d --name $(VM_NAME) --hostname $(VM_NAME) --privileged --network $(NETWORK) \
	  -p 127.0.0.1:$(VM_SSH_PORT):22 -p 127.0.0.1:$(VM_HTTP_PORT):80 $(VM_IMAGE)
	test -f $(VM_KEY) || ssh-keygen -q -t ed25519 -N "" -C mlops-vm -f $(VM_KEY)
	docker cp $(VM_KEY).pub $(VM_NAME):/home/ubuntu/.ssh/authorized_keys
	docker exec $(VM_NAME) chown ubuntu:ubuntu /home/ubuntu/.ssh/authorized_keys
	ssh-keygen -R "[127.0.0.1]:$(VM_SSH_PORT)" -f $(KNOWN_HOSTS) >/dev/null 2>&1 || true
```

The `vm-up` target has five commands:

1. `docker run`: runs the VM container in the background (`-d`) with the name and hostname `mlops-vm`. `--privileged` is needed for systemd. `--network mlops-lab` puts it next to MLflow so that `http://mlflow:5000` works from inside the VM. The two `-p` options open the SSH and HTTP ports only on `127.0.0.1` of the laptop.
2. `test -f ... || ssh-keygen ...`: if the SSH key does not exist yet, it creates an `ed25519` key pair without a passphrase (`-N ""`). If it exists, it does nothing (it does not change the key).
3. `docker cp`: puts the public key into the VM as the `authorized_keys` of the user `ubuntu`.
4. `docker exec ... chown`: makes `ubuntu` the owner of the file (otherwise SSH rejects it).
5. The `ssh-keygen -R` line: removes the old host key from `known_hosts`. The `|| true` part means if there was nothing to remove (or the `known_hosts` file did not exist yet), make does not fail and continues. The reason: every new VM has a new host key, and SSH with the old key gives the warning `REMOTE HOST IDENTIFICATION HAS CHANGED`.

```makefile
vm-ssh:
	ssh -i $(VM_KEY) -p $(VM_SSH_PORT) -o UserKnownHostsFile=$(KNOWN_HOSTS) -o StrictHostKeyChecking=accept-new ubuntu@127.0.0.1
```

The `vm-ssh` target: logs in to the VM as `ubuntu` with our key (`-i` the key, `-p` the port).

```makefile
release:
	rm -rf dist
	uv build --wheel
	uv export -q --no-dev --no-emit-project --no-hashes --format requirements-txt -o deploy/requirements.txt
```

The `release` target: prepares two things to be sent.

- `rm -rf dist` and `uv build --wheel`: deletes the old folder and builds the application wheel in `dist/` (`churn-0.1.0-py3-none-any.whl`).
- `uv export ...`: turns the locked libraries from `uv.lock` into a `requirements.txt`. `--no-dev` removes the development tools, `--no-emit-project` removes the project itself (because the wheel is separate), `--no-hashes` is there for simplicity, and `-q` is quiet.

```makefile
deploy: release
	cd deploy && uv run ansible-playbook deploy.yml -e ansible_port=$(VM_SSH_PORT) --private-key $(VM_KEY)
```

The `deploy` target: `deploy: release` means `release` runs first. Then it runs the playbook inside the `deploy` folder. `-e ansible_port=...` and `--private-key` pass the values of the Makefile variables to Ansible, so if you change the port (`VM_SSH_PORT=2224`) the deployment follows it.

```makefile
rollback:
	cd deploy && uv run ansible-playbook deploy.yml -e ansible_port=$(VM_SSH_PORT) --private-key $(VM_KEY) \
	  -e model_uri=models:/churn/$(VERSION)
```

The `rollback` target: the same deployment, but with `-e model_uri=models:/churn/$(VERSION)`, which sets the model to a specific version. Usage: `make rollback VERSION=1`. Only the settings file changes and the service is restarted, so it is fast. This target does not run `release` (the code does not change), but it needs the `dist/` folder to exist already. To go forward again: `make deploy` (it goes back to `@champion`).

The command lines must start with a TAB, not spaces.

---

## Questions to think about

1. If someone edits the file `/etc/churn-api/churn-api.env` by hand inside the VM and then we run `make deploy`, what happens? What does this mean for the "source of truth"?
2. Why is `Reload nginx` a handler and not part of the task itself? If ten tasks change the Nginx settings, how many times is it reloaded?
3. uvicorn listens only on `127.0.0.1`. If we change it to `0.0.0.0` and also open port 8000 in `docker run`, what danger appears and what does Nginx lose?
4. Suppose you set `mlflow_uri` to `http://localhost:5050`. Where and how does the deployment fail? Why is this better than not failing and bringing up a broken service?
5. What is the difference between `Restart=on-failure` and `Restart=always`? When is `always` unpleasant?
