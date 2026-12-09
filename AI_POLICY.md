# AI Contribution Policy

Kova welcomes AI-assisted and AI-generated contributions. We evaluate them on correctness, maintainability, security, provenance, and compliance with project policy and applicable licenses.

## Human accountability

Before merge, an accountable human submitter or reviewer, including an authorized representative submitting on behalf of an organization, must review the contribution and provide the PR-level attestation in [Contributing](CONTRIBUTING.md). This includes checking the origin and permitted use of third-party material and confirming that, to the best of their knowledge after reasonable review and verification, the contribution contains no confidential or unauthorized material.

Bots and models must never sign a DCO or fabricate a human signature or assent.

## Disclosure and provenance

For routine work, any one of the following satisfies AI assistance disclosure.

- A bot provenance trailer such as `Co-authored-by: sampokone[bot] <365479934+sampokone[bot]@users.noreply.github.com>`
- An `Assisted-by: <tool>` commit trailer
- A single `AI assistance: ...` line in the PR body

Both trailer forms record automated tool provenance for transparency. Neither asserts machine copyright authorship.

For higher-risk work such as ported algorithms, changes involving `unsafe`, FFI, or ABI, or imported third-party tables, document relevant sources and licenses and explain how the human reviewer verified the contribution. Identify any third-party material and preserve applicable notices.
