# Kova Organization Policies

Shared policies, contribution templates, and GitHub workflows for [kova-pl](https://github.com/kova-pl).

| Policy | Covers |
| --- | --- |
| [Governance](GOVERNANCE.md) | Maintainer authority, contributor rights, licensing, and policy updates |
| [Contributing](CONTRIBUTING.md) | Submission licenses, verification, and human attestation |
| [AI Policy](AI_POLICY.md) | AI-assisted contributions, accountability, and provenance |
| [Trademark Policy](TRADEMARK.md) | Kova trademarks and brand artwork |
| [Code of Conduct](CODE_OF_CONDUCT.md) | Community expectations and conduct reporting |
| [Security Policy](SECURITY.md) | Private vulnerability reporting |
| [License](LICENSE) | [Apache 2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT) at your option |

## Reusable Kova CI

Repositories can call the shared workflow on pull requests and pushes to `main`:

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  ci:
    uses: kova-pl/.github/.github/workflows/reusable-kova-ci.yml@main
    with:
      kova-version: latest
      # The test runner must write JUnit XML to this path.
      test-command: ./ci/run-tests
```

The workflow installs Kova using `setup-kova-ref` (a pinned commit by default),
then executes `test-command` directly, without a shell. The command must produce
fresh JUnit XML at the absolute path in `KOVA_TEST_REPORT`. The optional
`test-report` input changes its repository-relative location. The run fails if
the command fails, the report is missing or invalid, no test cases are reported,
or any reported case is skipped or failed. The caller is responsible for using a
runner that reports all its tests accurately. The reusable workflow also runs the
shared governance gate; the caller must configure the events shown above.
