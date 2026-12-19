# Contributing

Thanks for helping. Questions, bug reports and pull requests are welcome.

## Questions and bugs

Open an [issue](https://github.com/SebZar/php-sapnwrfc/issues/new/choose) and pick the matching
template. Remove passwords, hostnames and other connection details first. Security problems go
to a private advisory, see [SECURITY.md](SECURITY.md).

## Pull requests

1. Open an issue first for larger changes, so we agree on the approach before you write code.
2. Branch from `main` and keep one topic per pull request.
3. Build the extension and run the tests, see [Building from source](README.md#building-from-source) and [Testing](README.md#testing).
   Offline tests run without an SAP system. Mention in the pull request whether you also ran the
   online tests against an SAP system.
4. Add a test for a bug fix or new feature where possible (`tests/*.phpt`).
5. Update `docs/sapnwrfc.stubs.php` when the PHP API changes, and add an entry under
   `[Unreleased]` in [CHANGELOG.md](CHANGELOG.md).
6. Write commit messages in the form `type(scope): summary`, for example
   `fix(rfc_parameters): check RfcMoveTo return value`.

## Code notes

- Every string between PHP and SAP passes through `string_helper.c` (UTF-8 to SAP UC and back).
- New code must build on every supported PHP version (currently 8.2 to 8.6), TS and NTS.

## Upstream

This repository is a fork of [gkralik/php7-sapnwrfc](https://github.com/gkralik/php7-sapnwrfc).
Fixes that also apply there are offered upstream as well.
