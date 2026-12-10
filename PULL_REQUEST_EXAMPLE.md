# Example pull request

**Title:** Change the sample greeting for the branch tutorial

**Branches:** `tutorial` → `main`

## Purpose / Description

Change the greeting so learners can see which version of the script is running when they switch branches and confirm that the change reached `main` after merging.

## File Changes

[greet.py](./greet.py) — Replace the original greeting with a tutorial-specific message:

```diff
-print("Hello, world!")
+print("Hello from the tutorial branch!")
```

## Net Effect

Before the merge, `python greet.py` prints `Hello, world!` on `main`. After the merge, it prints `Hello from the tutorial branch!`. The script takes no arguments and gains no dependencies.
git