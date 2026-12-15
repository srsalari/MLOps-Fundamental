# Session 1 Lab — The First Churn Model

In this lab you build a tidy ML project, generate synthetic data and train your first model (the baseline).

Approximate time: 30 to 45 minutes.

## End result

At the end you should see this output:

```
{'roc_auc': 0.802, 'f1': 0.5969}
```

## Files in this folder

| File | Destination in project | Purpose |
| --- | --- | --- |
| `make_dataset.py` | `scripts/` | Generates synthetic customer data |
| `train.py` | `src/churn/` | Trains and evaluates the model |
| `params.yaml` | `configs/` | Settings (hyperparameters) |
| `Makefile` | Project root | Short commands `make data` and `make train` |
| `gitignore` | Project root, named `.gitignore` | Files that must not go into Git |

Line-by-line explanation of this session's code: [CODE.md](CODE.md) (open it in VS Code with Ctrl+Shift+V, or on GitHub).

## Prerequisites

- `git`
- `make`
- [`uv`](https://docs.astral.sh/uv/) (it installs Python 3.12 for you)
- Internet access, to download libraries in Step 2

Check:

```bash
git --version && make --version | head -1 && uv --version
```

### macOS

`git` and `make` come with the Xcode Command Line Tools:

```bash
xcode-select --install
```

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Linux (Ubuntu / Debian)

```bash
sudo apt update && sudo apt install -y git make curl
```

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Windows

Use WSL2. In PowerShell, run as Administrator:

```powershell
wsl --install -d Ubuntu
```

Restart your computer and open the Ubuntu app from the Start menu (or type `wsl` in PowerShell).

> **Important:** From here on, do not run any command in PowerShell. The Linux commands and all later steps work only inside the Ubuntu window (WSL2).
>
> How to tell: if the line starts with `PS C:\...>`, you are in PowerShell. In Ubuntu you see something like `name@pc:~$`.

To make sure Ubuntu is installed, run this in PowerShell:

```powershell
wsl -l -v
```

After installing `uv`, close the terminal and open it again.

## Steps

### Step 0 — Get this repo

```bash
git clone https://github.com/srsalari/MLOps-Fundamental.git ~/mlops-lab
```

If you already cloned it, just update it: `git -C ~/mlops-lab pull`

Keep the path of this folder in a variable:

```bash
K=~/mlops-lab/s01
```

```bash
ls $K
```

You should see the five files from the table above and this `README.md`.

### Step 1 — Create the project

```bash
mkdir -p ~/work/churn-mlops && cd ~/work/churn-mlops
```

```bash
git init -b main
```

```bash
uv init --package --name churn --python 3.12
```

### Step 2 — Install the libraries

```bash
uv add scikit-learn pandas pyyaml
```

This command creates the `.venv` environment and records the exact library versions in `uv.lock`.

### Step 3 — Copy the ready-made files

```bash
mkdir -p scripts configs
cp $K/make_dataset.py scripts/
cp $K/train.py src/churn/
cp $K/params.yaml configs/
cp $K/Makefile .
cp $K/gitignore .gitignore
```

### Step 4 — Generate the data

```bash
make data
```

Expected output:

```
wrote 5000 rows to data/raw/churn.csv (churn rate 36.1%)
```

### Step 5 — Train the model

```bash
make train
```

Expected output:

```
{'roc_auc': 0.802, 'f1': 0.5969}
```

- **ROC-AUC:** how well the model separates customers who left from customers who stayed. 0.5 means random guessing and 1 means perfect.
- **F1:** a combination of precision and recall for the "will leave" predictions.

### Step 6 — Reproducibility test and commit

Run it again; the numbers must be exactly the same:

```bash
make train
```

If Git does not know your name and email, set them once:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

```bash
git add . && git commit -m "feat: project skeleton + baseline training"
```

```bash
git status --short && git log --oneline
```

`git status` should print nothing and `git log` should show one commit.

## Definition of Done

- [ ] `make data` shows 5000 rows and a churn rate of 36.1%.
- [ ] `make train` gives the same `roc_auc` and `f1` twice in a row.
- [ ] The files `models/model.joblib` and `metrics.json` exist.
- [ ] `git status --short` prints nothing.
- [ ] The `data/` and `models/` folders are not in the commit.

## Project layout after the lab

```
churn-mlops/
├── src/churn/train.py
├── scripts/make_dataset.py
├── configs/params.yaml
├── data/raw/churn.csv        (not in Git)
├── models/model.joblib       (not in Git)
├── metrics.json              (not in Git)
├── Makefile
├── pyproject.toml
├── uv.lock
└── README.md
```

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `The token '&&' is not a valid statement separator` | A Linux command was run in PowerShell | Open the Ubuntu window (`wsl`) and run the command there |
| `command not found: uv` | The terminal was not reopened after installing | Close the terminal and open it again |
| `command not found: make` | `make` is not installed | See the Prerequisites section |
| `Makefile:4: *** missing separator` | The command line starts with spaces, not a TAB | Copy the `Makefile` from this folder again |
| `ModuleNotFoundError: No module named 'churn'` | `train.py` is in the wrong place | It must be at `src/churn/train.py` |
| `FileNotFoundError: data/raw/churn.csv` | The data was not generated | Run `make data` first |
| Your numbers differ from the expected output | `params.yaml` or the library versions changed | Copy `params.yaml` again |
| Very slow on Windows | The project was created under `/mnt/c` | Create the project in `~/work` inside WSL |

## Exercise

In `train.py` the decision threshold is written inside the code (`proba > 0.5`).

1. Move it to `configs/params.yaml` and change the code so that it reads it from there.
2. Run `make train`; the numbers must not change.
3. Set the threshold to 0.3. Which number changes and which does not? Why?
