# Merge Smoothly

> The greatest trick the devil ever pulled,
> was convincing the world he didn't exist.

or

> How to resolve and re-resolve lots of conflicts piecemeal
> without destroying blame/log history

## Overview

When resolving many conflicts across a wide, long changeset, it's
difficult to resolve everything 100% correctly in the first pass. It
isn't until we run tests and walk through the code that we realize we
should have take `their`'s here and `our`'s there `:)`.

The benefit to rebasing-out these iterative steps is that we can restore
`blame`'s ownership to the proper authors. Instead of `blame` displaying
an intermediary, "Resolve conflicts" commit, we instead see the commit
that originally introduced the line, as one would expect. This proves to
be a great benefit when debugging.

##### Note
Wherever possible, use commit SHAs instead of branch names;
the latter could change mid-flight, while SHAs are immutable.

## Merge

### Merge from upstream
```sh
git checkout -b merge/conflicts ${SHA_OF_ORIGIN_RELEASE}
git merge --no-ff ${SHA_OF_UPSTREAM_RELEASE}
```

### Ignore conflicts
```shell
git merge --no-ff ${SHA_OF_UPSTREAM_RELEASE}
git add --update
```

#### Sometimes a file needs removed manually
```shell
git status | grep U
git rm path/to/upstream/deleted/file.ext
```

### Commit changes
```shell
git commit

# Merge upstream from edx.org
#
# from edx:release
# into Stanford-Online:merge/conflicts
```

Be sure to keep the list of conflicts in the commit message
(should be the default);
this will be your checklist during conflict resolution.

## Resolve

### Create a new branch
```shell
git checkout -b merge/resolutions
```

### Resolve conflicts
```shell
vi path/to/file/with/conflicts
```

Search through conflict markers with this regex: `[<=>]\{7\}`

### Commit changes
```shell
git add path/to/file/with/conflicts
git commit -m 'Resolve path/to/file/with/conflicts'
```

Fix things, maybe, probably.
Some commits will be free-standing,
others will be amending earlier conflict resolutions.

## Resolve

### Put Humpty-Dumpty back together again

In a separate branch, rebase everything since the merge from upstream.

```shell
git checkout -b merge/rebase
git rebase -i merge/conflicts
```

Squash all "Resolve ..." commits into one, large "Resolve conflicts" commit.
If you re-resolve any conflicts, squash those above too.
For non-conflict related changes, rebase at your discretion,
but keep apart from the big "Resolve" commit.

### Re-merge from upstream

```shell
git checkout -b merge/candidate ${SHA_OF_ORIGIN_RELEASE}
git merge --no-ff ${SHA_OF_UPSTREAM_RELEASE}
```

There will be conflicts, but we'll overwrite them.

### Copy resolutions over, in-place
```shell
git checkout ${SHA1_OF_BIG_RESOLVE_COMMIT} -- .
```

### Manually remove files, if needed

```shell
git status | grep U
git rm path/to/upstream/deleted/file.ext
```

### Commit changes
```shell
git commit

# Merge upstream from edx.org
#
# from edx:release
# into Stanford-Online:merge/candidate
```

### Cherry-pick over additional commits

There may be a better way to do this;
I don't want to introduce an additional merge commit at this point.

```shell
git cherry-pick ${COMMIT_1_FROM_RESOLUTIONS_BRANCH} ${COMMIT_2_FROM_RESOLUTIONS_BRANCH} ...
```

You can now deploy from merge/candidate;
this is the droid you're looking for.

## Looking back at the branches

### Starting with
- `origin/release`  # Use a SHA, not a branch!
  - Local base for merge
- `upstream/release`  # Use a SHA, not a branch!
  - Remote base for merge

### Yields
- `merge/conflicts`
  - The merge is falsely resolved; conflict markers still in place.
- `merge/resolutions`
  - The merge is properly resolved, but the history/log is ugly:
    - blame is destroyed
    - commit markers commited in history
    - lots of ugly commits
- `merge/rebase`
  - The merge is properly resolved and history is mostly clean,
    but the blame is still broken.
- `merge/candidate`
  - The merge is properly resolved, blame is accurate. History looks like:
    - conflicts were resolved immediately, together
    - subsequent commits list further changes made to adapt local code
