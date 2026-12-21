<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <img src="patchwork/icon.svg" width="88" height="88" alt="">
</p>

<h1 align="center">Apptainer for Patchwork</h1>

<p align="center">
  The rootless container runtime behind Krater Compute.<br>
  A <a href="https://patchworklabs.org">Patchwork Labs</a> fork of
  <a href="https://github.com/apptainer/apptainer">apptainer/apptainer</a>.
</p>
<!-- markdownlint-enable MD033 -->

## What this is

[Apptainer](https://apptainer.org) runs containers as a normal user, with no
root and no daemon. [Krater](https://github.com/patchworklabsorg/krater), the
Project Ganymede portal, uses it to run member jobs in a rootless sandbox on
GPU machines.

This fork gives Krater a stable copy of Apptainer that follows upstream
releases. When Krater needs a change that upstream does not have, the change
goes here as a small patch.

This is not the official Apptainer project. For documentation, support and
general issues, go to [apptainer.org](https://apptainer.org/docs/) and
[apptainer/apptainer](https://github.com/apptainer/apptainer). The upstream
README is [here](../README.md).

## Branches

| Branch                | What it holds                                 |
| --------------------- | --------------------------------------------- |
| `patchwork` (default) | The latest upstream release plus our patches  |
| `main`                | A mirror of upstream `main`. No commits here. |

Krater builds from `patchwork`.

## Staying current with upstream

The [sync-upstream](workflows/sync-upstream.yml) workflow runs every day:

1. It mirrors upstream `main` to our `main`.
2. When upstream publishes a new release, it merges the release tag into a
   `sync/<tag>` branch and opens a pull request into `patchwork`. The
   `patchwork-upstream-sync` App opens the pull request, so CI runs on it and
   anyone on the team can approve it.
3. When the merge has conflicts with our patches, the workflow fails and lists
   the files. Resolve the merge by hand in a `sync/<tag>` branch.

Merge these pull requests with a merge commit. The repository allows only
merge commits, so the upstream history stays intact and the next sync can see
which release `patchwork` already has.

After a sync merges, rebuild the Krater image the same week.

## Patches

| Patch    | Why |
| -------- | --- |
| None yet |     |

Rules for a patch:

- Keep it small and self-contained, so upstream merges stay easy.
- Use a Conventional Commit message that says what the patch does and why
  Krater needs it.
- When the change is useful to everyone, offer it upstream too. Upstream needs
  a DCO sign-off (`git commit -s`).
- Never put host names, addresses or the names of the places where Krater runs
  in this repo. That configuration stays in private Krater config.

## Security

Apptainer's threat model trusts the content of the images it runs. So do not
rely on Apptainer alone to contain a hostile image. Krater must build each job
image from a base that Patchwork controls, and must run every job with the
sandbox flags.

- **A problem in upstream Apptainer:** report it to the Apptainer project. See
  [SECURITY.md](../SECURITY.md).
- **A problem in a Patchwork patch, or in how Krater uses this fork:** do not
  open a public issue. Email jasper@patchworklabs.org, or use the **Report a
  vulnerability** button on the
  [Security tab](https://github.com/patchworklabsorg/apptainer/security).

## License

Apptainer and this fork are under the licenses in [LICENSE.md](../LICENSE.md).
Patchwork patches use the same licenses.
