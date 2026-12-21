# Apptainer, Patchwork Labs fork

[![Patchwork Labs](patchwork/logo.png)](https://patchworklabs.org)

The container runtime behind Krater Compute. A fork of
[apptainer/apptainer](https://github.com/apptainer/apptainer), kept by
[Patchwork Labs](https://patchworklabs.org).

## What this is

[Apptainer](https://apptainer.org) runs containers as a normal user, with no
root and no daemon. [Krater](https://github.com/patchworklabsorg/krater), the
Project Ganymede portal, uses it to run member jobs in a rootless sandbox on
GPU machines.

This fork gives Krater a stable, pinned copy of Apptainer. When Krater needs a
change that upstream does not have, the change goes here as a small patch.

This is not the official Apptainer project. For Apptainer documentation,
support and general issues, go to [apptainer.org](https://apptainer.org/docs/)
and [apptainer/apptainer](https://github.com/apptainer/apptainer). The
upstream README is [here](../README.md).

## Branches

| Branch                     | What it holds                               |
| -------------------------- | ------------------------------------------- |
| `patchwork/v1.6` (default) | Upstream `v1.6.1` plus Patchwork patches    |
| `main`                     | A copy of upstream `main`. No commits here. |

Krater builds from the default branch. Each new upstream minor version gets a
new `patchwork/v1.N` branch, cut from the release tag.

## Patches

Patches sit on top of the upstream release tag, one commit per change.

| Patch    | Why |
| -------- | --- |
| None yet |     |

Rules for a patch:

- Keep it small, and keep it to one commit, so a rebase onto the next release
  stays easy.
- Use a Conventional Commit message that says what the patch does and why
  Krater needs it.
- When the change is useful to everyone, offer it upstream too. Upstream needs
  a DCO sign-off (`git commit -s`). When upstream merges the change, remove
  our copy at the next rebase.
- Never put host names, addresses or the names of the places where Krater runs
  in this repo. That configuration stays in private Krater config.

## Keeping up with upstream

We watch upstream releases and security advisories. On a security release:

1. Fetch the new tag: `git fetch upstream --tags`.
2. Rebase the patches onto it:
   `git rebase --onto vX.Y.Z vOLD patchwork/v1.N`.
3. Build, run the tests, and push.
4. Rebuild the Krater image the same week.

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
