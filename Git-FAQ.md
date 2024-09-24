> [!note]
> Work in progress! Still very incomplete.

## General

### What should my commit message be?
**TODO**

### There are automatic changes by Unity (e.g., meta files). Which files should I commit?
**TODO**

### I lost a commit / I messed up during a rebase and my work is lost / how do I go back to an earlier state?
Assuming you've accidentally overwritten/deleted a branch or commit, and can't just use a combination of `git log/branch/checkout` to get back to an earlier state, there's still one tool that can help in some cases: `git reflog`.

If you execute this command, you will get a list of earlier states that your repo was in—"earlier" as in "earlier on disk", not "earlier in the repo's history". If you see a state that looks like it might have what you want, just note the commit hash on the left and do `git checkout <COMMIT-HASH>`.

## Rebases

### I've pushed something I didn't want to / I need to change the commit history / I need to edit older commits.
To do any of these, you need to do an *interactive rebase*. This can be a bit daunting the first few times, but it's a very useful tool for use cases like these.

### What exactly is a merge, what exactly is a rebase?
Both of these are used in situations where you have some remote commits (e.g., on a `master` branch) and some local commits, and want to integrate the two branches.
A merge creates a special *merge commit* that combines remote changes into the local branch (advantage: easy to do, disadvantage: creates a merge commit each time you do this).
A rebase takes the current commits, and re-applies them (aka, rebases them) *on top of* the remote commits (advantage: clean history, disadvantage: needs a force push).
Read this article for some nice diagrams and a more detailed explanation: https://www.atlassian.com/git/tutorials/merging-vs-rebasing

### How do I rebase a branch?
> [!CAUTION]
> A rebase can mess up unpushed changes, so push your changes first. Even more important, a rebase *followed by a force push* can even mess up remote/pushed changes! Please only do a force push if you are 1) certain that your local state is right and complete, and 2) nobody else works on this branch right now.

Warnings like the above probably don't help with the trepidation around rebases, but it is important to keep this in mind—only do a force push if you are sure you want to overwrite the remote branch.

By the way, to get a more detailed explanation around how to do rebases, there's a [short introduction here](https://git-scm.com/docs/git-rebase#_interactive_mode) and a [more detailed one here](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History).

Here's a step-by-step rundown of how to do an interactive rebase (i.e., to change the commit history). Please read all the steps first before starting the rebase if you haven't done one before.
0. `git pull` to make sure you have all recent changes pulled in.
1. `git rebase --committer-date-is-author-date -i origin/master` to actually start the rebase. An editor will open after this.
   - The first parameter ensures the commits retain their correct authoring date.
   - The `-i` makes this an *interactive* rebase, meaning that you control how the history is rewritten.
   - The `origin/master` is the target branch onto which you want to rebase. Usually, this is the remote master branch.
2. In the 

### Why am I getting so many merge conflicts in a rebase?
The actual explanation is still a **TODO**, but to alleviate this problem, do `git config --global rerere.enabled true` followed by `git config --global rerere.autoupdate true` (remove the `--global` if you only want to do this for the current repo). `rerere` is a mechanism in git that keeps track of already-resolved conflicts and how you resolved them, and then re-applies them if it encounters them again.

## LFS

### What is LFS, how does it work?
**TODO**

### How do I add a large file / an external plugin to LFS?
**TODO**

### The git diff is unhelpful, it doesn't show the file contents. How do I fix this?
When looking at a `git diff` (e.g., when resolving merge conflicts) of an LFS file, it may be the case that
rather than displaying the contents of the file, the LFS metadata file is compared
(starting with `version https://git-lfs.github.com/spec/v1`).

To fix this, run:
```bash
git config diff.lfs.textconv cat
```

## Troubleshooting

### Possible GitScripts errors / CI fails
**TODO**

### Possible LFS trouble
**TODO**