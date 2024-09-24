> [!warning]
> Work in progress!

**TODO: TOC here**

## General

### What should my commit message be?
**TODO**

### There are automatic changes by Unity (e.g., meta files). Which files should I commit?
**TODO**

## Rebases

### I've pushed something I didn't want to / I need to change the commit history / I need to edit older commits.
**TODO**

### What exactly is a merge, what exactly is a rebase?
**TODO**

### How do I rebase a branch?
**TODO**

### Why am I getting so many merge conflicts in a rebase?
**TODO**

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