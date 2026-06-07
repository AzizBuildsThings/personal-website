# Saving versions so you never lose a design

The painful part earlier — "bring back the original," "no, the newest one" — disappears once every version is a git commit. Here's the whole workflow in plain terms. You don't need to understand git deeply; four commands cover 95% of it.

## One-time setup (in your project folder)

```bash
git init
git add .
git commit -m "First version: slate-blue + off-white + rust"
```

That's it — your first version is now saved permanently.

## The everyday loop

Whenever you reach a design you like and want to lock it in:

```bash
git add .
git commit -m "short description of this version"
```

Think of each commit as a labelled snapshot. Good messages make them easy to find later, e.g.:

- `"blush-rose monochrome with ivory"`
- `"coffee + beige with rust accents"`
- `"slate background, off-white panels"`

## Seeing your history

```bash
git log --oneline
```

Prints every saved version with its label and a short ID, like:

```
a1b2c3d slate background, off-white panels
e4f5g6h coffee + beige with rust accents
i7j8k9l blush-rose monochrome with ivory
```

## Going back to an old version

To **look at** an old version without losing your current one:

```bash
git checkout e4f5g6h
```

(use the ID from `git log`). To come back to the latest:

```bash
git checkout main
```

To **permanently return** to an old version as your new starting point:

```bash
git revert --no-commit e4f5g6h..HEAD
git commit -m "back to coffee + beige version"
```

## The mental model

- `commit` = save a labelled snapshot
- `git log` = your list of snapshots
- `checkout` = time-travel to peek at one
- Nothing is ever truly lost once it's committed

## Tip for working with Claude Code

Tell it: **"commit this as 'version name' before we try the next change."** Then experiments are always safe — if a direction doesn't work, you ask it to revert to the last commit and you're instantly back. This is the single biggest upgrade over editing in a chat window.
