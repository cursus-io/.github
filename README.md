# Cursus Community

This repository maintains the public profile and shared community guidance for
the [cursus-io organization](https://github.com/cursus-io).

Community documentation is maintained here following the retirement of the
`cursus-io/cursus-io` repository.

## Community documents

- [Organization profile](profile/README.md)
- [Contributing guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Apache 2.0 license](LICENSE)

For organization-wide improvements, open a
[community proposal](https://github.com/cursus-io/.github/issues/new?template=community_proposal.yml)
or a [community documentation request](https://github.com/cursus-io/.github/issues/new?template=documentation_improvement.yml).
For other organization-wide questions, use this repository's
[issues](https://github.com/cursus-io/.github/issues).
Report project-specific bugs and feature requests in the affected repository.

Community documentation pull requests use the
[PR template](.github/pull_request_template.md) to describe their purpose,
related discussion, intended readers, documentation changes, and validation.

## How these files are used

GitHub displays `profile/README.md` on the organization's public profile.
The root `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` serve as defaults for
organization repositories that do not have their own files of the same type.
Project-specific guidance takes precedence when present.

The issue forms and PR template also provide organization defaults for
repositories without their own templates. They direct organization-wide requests
to this community repository; project-specific requests belong in the affected
project. A repository's own issue templates or issue-template configuration take
precedence over the shared issue forms, and its own PR template takes precedence
over the shared PR template.

The `.github/CODEOWNERS` file applies only to this repository. Branch protection,
rulesets, and workflow configuration are managed separately for each repository.
