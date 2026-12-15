# Session 9 Homework

Deadline: before Session 10 starts. Do all the work on a new branch and merge it into `main` with one Pull Request. Part 1 is optional, but Parts 2 and 3 are required.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-9
```

The image `churn-api:0.7.0` must be built on your machine (`docker images churn-api`) and the Trivy database must be on disk.

## 1. Optional: SBOM with Syft

An **SBOM** (software bill of materials) is a list of all the packages inside an image. The Syft tool creates it.

```bash
syft --version
```

Create an SBOM of the image (SPDX JSON format) and keep the file next to the project (you do not need to commit it, because it is about 3.5MB):

```bash
syft -q churn-api:0.7.0 -o spdx-json=sbom.spdx.json
```

Then check the following and write your answers in your own words:

- How many packages are in the SBOM, and of what types (Debian packages and Python packages)?
- Find the versions of three packages of your choice in the SBOM (for example `fastapi`, `mlflow`, `pillow`) and compare them with `uv.lock`.
- Scan the SBOM itself with Trivy (`trivy sbom ...` with the options `--skip-db-update --offline-scan`) and compare the result with `trivy image` on the image itself. Look at the difference, write why you think it happened, and say which one you would choose for the quality gate.
- Try the same with the CycloneDX format (`-o cyclonedx-json=...`) and write whether you saw any difference.

If Syft is not installed, skip the optional part and write below that it was not installed.

## 2. Document the remaining findings

In the session, 63 Debian findings remained that have no fix. You must record the risk **deliberately**, not ignore it.

1. Get the list of HIGH and CRITICAL findings without `--ignore-unfixed` (for example as JSON or a table) and look at it yourself.

2. Choose at least **three findings** that you think are the most important or the most interesting. For each one, write the following:

| Column | Description |
| --- | --- |
| ID | The CVE, the package name and the installed version |
| Status | `affected`, `will_not_fix` or something else |
| Risk in this service | Is this package really used in our service? Does user input reach it? (One or two sentences) |
| Decision | We accept it for now / we change the base image / ... and when we will review it |

3. You have two ways to record this; choose one (or both):

- A `SECURITY.md` file in the project root with the table above;
- A `.trivyignore` file where each CVE is on one line and **each line has a comment above it (the reason)**.

4. If you chose `.trivyignore`, check that `trivy image` (with the same options as `make scan`, plus the ignore file) no longer shows those findings, and write what the difference is between "ignoring with a reason" and "not seeing".

## 3. One paragraph

Write one short paragraph (five to eight sentences) that answers these questions:

- In this session we did three things to make the image safer (multi-stage, non-root user, `.dockerignore`). What danger does each of these three stop?
- Why is a Trivy scan alone not enough? (Think about the finding from the experiment with the `.env` file.)
- Where would you make the scan a "gate" that fails on a fixable vulnerability, and where would you not?

The text must be your own.

## 4. Commit and push

The SBOM file must not go into Git. If you did Part 1, first add it to `.gitignore`:

```bash
echo 'sbom*.json' >> .gitignore
```

Then commit only your own files (whichever ones you created):

```bash
git add .gitignore SECURITY.md .trivyignore && git commit -m "docs: security notes and homework 9"
```

If you did not create one of the two files, remove its name from the `git add` command.

```bash
git push -u origin feature/homework-9
```

Create a Pull Request in Gitea and merge it, then:

```bash
git switch main && git pull
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s09
```

2. The output of `make scan` on the final image
3. The `SECURITY.md` or `.trivyignore` file (with a reason for each finding)
4. The paragraph from Part 3
5. If you did Part 1: the number of packages in the SBOM, the versions of the three packages you found, and your explanation of the `trivy sbom` versus `trivy image` comparison

## Grading guide

| Part | What is checked |
| --- | --- |
| 2 (required) | At least three findings with an ID, a status, a risk specific to this service and a decision; no finding is left without a reason |
| 3 (required) | All three measures are explained with the danger each one stops; the text is personal and not copied |
| 1 (optional) | The SBOM was really created, and the comparison with `trivy image` has numbers and reasoning |
| Overall | `verify.sh s09` is green; the PR is merged into `main`; no key or `.env` is in any commit |
