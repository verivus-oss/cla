# verivus-oss Contributor License Agreement

This repository hosts the Contributor License Agreement (CLA) for all
open-source projects in the [`verivus-oss`](https://github.com/verivus-oss)
organization.

- **[`CLA.md`](./CLA.md)** is the agreement contributors accept.
- Signatures are recorded automatically in the **private**
  `verivus-oss/cla-signatures` repository (not public), keyed by GitHub
  username.

## How signing works

Every repo in the org runs the [CLA Assistant Lite](https://github.com/contributor-assistant/github-action)
GitHub Action (`.github/workflows/cla.yml`). When you open a pull request:

1. The bot checks whether every commit author in the PR has already signed.
2. If not, it posts a comment and sets a **failing** status check.
3. You sign by posting this exact comment on the PR:

   > I have read the CLA Document and I hereby sign the CLA

4. The bot records your signature and flips the check to **passing**.

You only sign once. The signature then applies to every `verivus-oss` repo.

## For maintainers

- Org members and bots are listed in the `allowlist` input of each repo's
  `cla.yml` and do not need to sign.
- Signatures are stored in the private `verivus-oss/cla-signatures` repo via an
  org-level `PERSONAL_ACCESS_TOKEN` secret (a PAT with write access there).
- The action is pinned to commit `ca4a40a7d1004f18d9960b404b97e5f30a505a08`
  (v2.6.1). The upstream project is archived, so review before bumping.
- To revise the agreement, bump the version path (e.g.
  `signatures/version2/cla.json`) so existing contributors re-sign the new text.
