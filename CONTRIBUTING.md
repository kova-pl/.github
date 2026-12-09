# Contributing to Kova

This guide applies to contributions across the `kova-pl` organization.

## Before you open a pull request

1. Branch from `main`, or the active release branch identified by the repository.
2. Keep each PR focused and use English Conventional Commits such as
   `feat(std): add a range iterator` or `fix(compiler): preserve region bounds`.
3. Run the repository's relevant tests and checks. Record what ran, the results,
   and any checks you could not run in the PR.
4. Keep credentials, confidential material, and machine-local paths out of the
   diff. Identify any third-party material, its source, and its license, and
   preserve required notices.

## Contribution license

By intentionally submitting an original contribution for inclusion in Kova, you
offer that contribution under **both Apache-2.0 AND MIT**, without additional
terms. This gives every recipient the choice to use and distribute original Kova
code and documentation under **Apache-2.0 OR MIT**.

Your Apache-2.0 submission is made under Section 5 and includes the patent
license in Section 3 to the extent specified there. Your MIT submission grants
the permissions in the MIT License, subject to its notice requirements.
Third-party material retains its identified license terms. Brand artwork is
covered by the [trademark policy](https://github.com/kova-pl/.github/blob/main/TRADEMARK.md).

## AI assistance and provenance

Routine AI disclosure is satisfied by a `Co-authored-by: <name>[bot] <...>`
or `Assisted-by: <tool>` commit trailer, or one `AI assistance: ...` line
in the PR. For ported algorithms, `unsafe`/FFI/ABI changes, or third-party
tables, document sources, licenses, and how you verified the contribution.
See the [AI policy](https://github.com/kova-pl/.github/blob/main/AI_POLICY.md).

## Human attestation

Before merge, an accountable human submitter or reviewer must affirm the
following in the PR body or a comment. An authorized representative may attest
on behalf of their organization.

> I reviewed this contribution and am authorized to submit it or confirm its
> submission under the contribution terms above. I identified any known
> third-party material and its applicable terms in this PR. To the best of my
> knowledge after reasonable review and verification, this contribution contains
> no confidential or unauthorized material.

Kova uses this PR-level attestation in place of mandatory per-commit DCO
sign-off.

## Project policies

- [Governance](https://github.com/kova-pl/.github/blob/main/GOVERNANCE.md)
- [Code of conduct](https://github.com/kova-pl/.github/blob/main/CODE_OF_CONDUCT.md)
- [Security reporting](https://github.com/kova-pl/.github/blob/main/SECURITY.md)
