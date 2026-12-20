---
title: "I want to do the equivalent of `git cherry-pick` on a different repository."
description: "The easiest method is to git fetch the source repository and then git cherry-pick, which can be done even without a common commit history."
pubDatetime: 2026-12-20T15:47:00+09:00
---
You can use normal `git cherry-pick` even for a different repository.

**The easiest method is to `git fetch` the source repository and then `git cherry-pick`.** It works even between repositories that do not share a common commit history.

## **Method 1: git fetch + cherry-pick (recommended)**

Assume the following directory structure.

```
workspace/
├── repo-A/  # source
└── repo-B/  # destination
```

```
cd repo-B

# Fetch the source branch
git fetch ../repo-A main

# Bring in a specific commit
git cherry-pick -x <commit-hash>
```

The same applies when the source is on GitHub.

```
git fetch https://github.com/user/repo-A.git main
git cherry-pick -x <commit-hash>
```

Specifying `-x` records the source commit hash in the commit message.

`git remote add` is not required.

## **Method 2: Apply via patch**

If you do not want to `fetch` the source repository, you can also use a patch.

```
cd repo-A

git format-patch -1 <commit-hash> --stdout > /tmp/change.patch

cd ../repo-B

git am /tmp/change.patch
```

You can also run it directly via a pipe without generating an intermediate file.

```
git -C repo-A format-patch -1 <commit-hash> --stdout \
  | git -C repo-B am
```

## **Comparison of methods**

| Item               | fetch + cherry-pick | format-patch + am |
| ---------------- | ------------------- | ----------------- |
| Common commit history        | Not required                  | Not required                |
| Preserving commit messages     | ○                   | ○                 |
| Preserving author information      | ○                   | ○                 |
| Fetching source Git objects | Yes                  | Not required                |
| Conflict resolution         | Easy                  | Depends on the situation             |
| Preserving commit hashes      | ×                   | ×                 |
| Offline patch handoff   | Not suitable                 | ○                 |

## **If a conflict occurs**

You can resolve it in the same way as a normal `cherry-pick`.

```
# After manually fixing the conflict
git add .
git cherry-pick --continue
```

To cancel:

```
git cherry-pick --abort
```

Basically, the following two lines accomplish the goal.

```
git fetch ../repo-A main
git cherry-pick -x <commit-hash>
```

If the directory structure or file paths differ between repositories, `git format-patch` + `git am`, which allows path conversion, is more suitable.
