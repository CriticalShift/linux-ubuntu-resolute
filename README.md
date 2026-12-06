# linux-ubuntu-resolute (mirror)

A mirror of Canonical's Ubuntu 26.04 "Resolute" kernel tree on Launchpad
(`https://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/resolute`).
Shield builds fetch their kernel source from here (`KERNEL_URL` in
`kernel/Taskfile.yml` of CriticalShift/shield-ubuntu).

## Branches

- `ci` is the default branch. It holds only the sync: the workflow
  `.github/workflows/sync.yml`, the script `.github/scripts/sync-mirror` and
  this README. It has no kernel source.
- `master` and the `Ubuntu-*` tags are exact copies of Launchpad's.
- Other branches (`master-next`, `hwe-7.3`, ...) are not synced.

## The sync

`sync.yml` runs daily and can be dispatched by hand (input `dry_run` lists what
would be pushed and pushes nothing). It adds new `Ubuntu-*` tags and
fast-forwards `master`. It never deletes or force-pushes a ref. It fails when:

- a tag exists here with a different SHA than on Launchpad (the tag is left
  alone);
- `master` is not a fast-forward (it is left alone);
- Launchpad lists no `Ubuntu-*` tags.

A tag whose series has no tag here, and no tag with the same upstream version,
is skipped with a warning: sync it by hand (the recipe is in
`public-docs/docs/build/releases.mdx` in shield-ubuntu, "Kernel security
updates"). A skipped tag does not fail the run.

GitHub disables a scheduled workflow after 60 days without repository
activity. Enable it again with
`gh workflow enable sync.yml -R CriticalShift/linux-ubuntu-resolute`.

## Changing the sync

The canonical copies are `kernel/mirror/{sync.yml,sync-mirror,README.md}` in
CriticalShift/shield-ubuntu (this repo cannot fetch from a private repo). Edit
them there, test with `scripts/test-sync-mirror`, then copy them to the `ci`
branch here.

Never `git push --mirror` to this repo: it would delete `ci`, the default
branch, along with every other ref Launchpad lacks.
