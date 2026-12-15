# Session 10 Homework

Deadline: before Session 11 starts. Do all the work on a new branch and merge it into `main` with one Pull Request. Part 1 is optional, but Parts 2 and 3 are required.

```bash
cd ~/work/churn-mlops && git switch main && git pull && git switch -c feature/homework-10
```

The practice VM (`mlops-vm`) must be running and `make deploy` must work against it (`docker ps --filter name=mlops-vm`). MLflow must be running too.

## 1. Optional: one change in the playbook

Make one small change in `deploy/templates/churn-api.logrotate.j2` or `deploy/deploy.yml`, in a way that you can see its effect. Some examples (choose one):

- Raise log retention from 7 to 14 copies (define the value as a variable in `vars`, do not put a fixed number in the template).
- Create a new variable for the Nginx `proxy_read_timeout`.

Then do these things and write down the result:

1. Run the dry run (`--check --diff`) and note the difference that Ansible showed.
2. Run `make deploy` and see in the `PLAY RECAP` how many tasks changed.
3. Run `make deploy` again and write what `changed` was and why.

## 2. Document the rollback scenario

The scenario: this morning you deployed the new model (a fresh `@champion`). Half an hour later a report comes in that the predictions look strange. It is late at night and you are not available; your colleague has only the `RUNBOOK.md`.

1. Complete and rewrite the project's `RUNBOOK.md` so that its **Rollback** section clearly answers these:

| Question | What must be in the document |
| --- | --- |
| How do I find out which model version is serving now? | The command and where to look in its output |
| How do I go back to the previous version? | The exact command, how long it takes and what is restarted |
| How do I make sure the rollback is complete? | The check command and the expected result |
| What do I do if the rollback itself fails? | At least two likely causes and where to look (the logs) |
| How do I go forward again? | The command, and when it is right to do so |

2. **Really test** the document: do a rollback and a roll-forward yourself using only the `RUNBOOK.md` (without looking at the README). Wherever you got stuck or a command was missing, fix the document right there.

3. The other sections of the document (Service overview, Start/stop, Check health, Logs, Who to call) must be filled in too, and no `...` may be left in it.

4. At the end of the document, add a short section called "Known limits" and write honestly what limits this deployment method has. Think about these: several services at once? Do we need downtime? Who has access to the VM? What happens if the VM itself dies?

## 3. One paragraph

Write one short paragraph (five to eight sentences) that answers these questions:

- What is the difference between Ansible and a `bash` script that runs the same commands one after another? (Think about idempotency and `--check`.)
- What does Terraform do, and why did we not use it in place of Ansible (or Ansible in place of it)?
- In which situation would you prefer deploying on a VM to Kubernetes, and in which situation the opposite?

The text must be your own.

## 4. Commit and push

```bash
git add RUNBOOK.md deploy && git commit -m "docs: rollback runbook and homework 10"
```

If you did not do Part 1 and the `deploy` folder has no changes, remove its name from the command.

```bash
git push -u origin feature/homework-10
```

Create a Pull Request in Gitea and merge it, then:

```bash
git switch main && git pull
```

## Send to the instructor

1. The output of this command:

```bash
~/mlops-lab/scripts/verify.sh s10
```

2. The final `RUNBOOK.md` file
3. A short text that says where you got stuck while testing the runbook and what you fixed
4. The paragraph from Part 3
5. If you did Part 1: the `--check --diff` difference, the `PLAY RECAP` summary of the first and second runs, and your explanation

## Grading guide

| Part | What is checked |
| --- | --- |
| 2 (required) | A runbook with no blanks; exact rollback and check commands that can be run; two likely causes of a failed rollback; an honest "Known limits" section; a sign that the document was really tested |
| 3 (required) | All three questions are answered; the difference between idempotent and a simple script is clear; the text is personal and not copied |
| 1 (optional) | The change was made with a variable (not a fixed number), and the `--check --diff` difference and the `changed` of the second run are explained with reasoning |
| Overall | `verify.sh s10` is green; the PR is merged into `main`; no key or password is in a commit (the file `~/.ssh/mlops_vm` must never go into Git) |
