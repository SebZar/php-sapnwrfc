# Security policy

## Supported versions

Security fixes go into the latest release. Please update to it before you report a problem.

| Version | Supported |
|---|---|
| 2.2.x | yes |
| older | no |

## Reporting a vulnerability

Please do not open a public issue for security problems.

Report them privately through
[GitHub security advisories](https://github.com/SebZar/php-sapnwrfc/security/advisories/new).
Include the extension version, PHP version, SAP NW RFC SDK version and a minimal reproduction.
Do not include real credentials or connection details.

This project is maintained in spare time, without a support contract. The goal is a first
answer within 14 days. During holidays or busy weeks it takes longer. If you hear nothing after
14 days, a short reminder on the advisory helps.

Once a fix is released, the advisory is published with credit to you, unless you prefer to stay
anonymous.

## Where security problems usually are

Most security fixes affecting this extension land in PHP itself or in the SAP NW RFC SDK, not in
this extension. Keep both up to date:

- PHP: install the current patch release of your PHP version. The prebuilt DLLs target one PHP
  patch release each. They usually load in later patch releases of the same minor version as
  well. If you need a build for your exact PHP version, build the extension from source, see
  [Building from source](README.md#building-from-source).
- SAP NW RFC SDK: use the latest patch level, see SAP Note 2573790. Vulnerabilities in the SDK
  belong to SAP. Report those through SAP's own channels.
