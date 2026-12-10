# Git branch tutorial

Practice creating a branch, committing a change, and merging it back into `main`. You'll need Git and Python 3. Run the commands from this repository's root.

## 1. Start on `main`

Run `git status` and confirm you're on `main`. If there are no commits yet, create the starting commit:

```sh
git add README.md greet.py
git commit -m "Add branch tutorial sample"
```

Run `python greet.py`. It should print `Hello, world!`.

## 2. Create a branch and change the greeting

```sh
git switch -c tutorial
```

Replace the line in [greet.py](./greet.py) with:

```python
print("Hello from the tutorial branch!")
```

Run `python greet.py` to see the new greeting, then commit the change on `tutorial`:

```sh
git add greet.py
git commit -m "Change the greeting on the tutorial branch"
```

## 3. Switch back and merge

```sh
git switch main
python greet.py
```

You'll see `Hello, world!` again because `main` doesn't have the new commit yet. Merge `tutorial` into `main`:

```sh
git merge tutorial
python greet.py
```

Now `main` prints `Hello from the tutorial branch!`. These steps are local; no push is needed.
