# Session 1 Homework — Move the decision threshold into config

In the first version of `train.py`, the number `0.5` was written directly in the code (`proba > 0.5`). This number is the **decision threshold**: the model gives a probability, and anything above the threshold counts as "this customer will leave". This is exactly the kind of hard-coded value that the lecture called a bad habit.

> **Check first.** The `s01` files in this repository already contain the finished change (an `eval:` block in `params.yaml`, read by `train.py`). If you built your project by copying them, tasks 1 and 2 are already done: read the code to see how it works, then go straight to task 3. Session 2, Step 0 shows how to check.

## Tasks

1. Move the threshold to `configs/params.yaml` and change the code so it reads the value from there.
2. Run `make train`. The numbers must not change.
3. Set the threshold to `0.3`, run `make train` again, and note which metric changes and which one does not. Write one or two sentences explaining why.

## Hint

Be careful which section of `params.yaml` you put the threshold under. If you hit an error, send it to the instructor: that error is the lesson of Session 2.
