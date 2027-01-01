# Contributing to Cursus projects

Contributions to the cursus-io ecosystem are welcome. This guide provides
organization defaults; follow the affected repository's own contributing guide,
pull request template, and development instructions when available.

## Choose a project

- [Cursus](https://github.com/cursus-io/cursus): message broker and Go client
- [Tabellarius](https://github.com/cursus-io/tabellarius): CDC connector
- [Java client](https://github.com/cursus-io/cursus-java)
- [Python client](https://github.com/cursus-io/cursus-python)

For build and test commands, read the project's README. Cursus also provides a
[contributing guide](https://github.com/cursus-io/cursus/blob/main/.github/CONTRIBUTING.md)
and [design principles](https://github.com/cursus-io/cursus/blob/main/docs/contributing/README.md).

## Discuss a change

Search the affected project's issues and pull requests before opening a new one.
For a bug, include the version, environment, reproduction steps, and expected and
actual behavior. Remove credentials and private data from logs and examples.
Discuss substantial changes with the maintainers before implementation.

For organization-wide questions and changes to these documents, use the
[community issue tracker](https://github.com/cursus-io/.github/issues).

## Submit a pull request

1. Fork and clone the affected repository, or use a checkout you can push to.
2. Create a focused branch from the current `main`, such as `fix/example` or
   `docs/example`.
3. Keep the change focused and update relevant documentation and tests.
4. Run the project's formatting, lint, and test commands. Include the results
   and any checks you could not run in the pull request description.
5. Sign and sign off commits with `git commit -s -S`, using a signing key
   registered with GitHub.
6. Open a pull request against `main`, follow its template when present, and
   address review feedback. The default branch accepts squash merges.

Read each repository's license before contributing. Follow the
[Code of Conduct](CODE_OF_CONDUCT.md) in issues, pull requests, and other
community interactions.
