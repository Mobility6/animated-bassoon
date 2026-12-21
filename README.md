# Website Integration Files

This repository currently contains website integration assets, including a service-worker JavaScript file and a Monetag verification file.

## Repository contents

- `.github/` — GitHub configuration.
- `.gitignore` — ignore rules.
- `LICENSE` — license file.
- Monetag verification file — a file whose name contains the verification markup.
- `sw (12).js` — service-worker script.

## Configuration review warning

The checked-in service-worker bundle contains a different domain/zone configuration from the loader configuration in the other integration files. The `.github/ISSUE_TEMPLATE/custom.md` file also contains service-worker loader code rather than a normal issue-template document. Treat these as unresolved configuration and repository-structure concerns. Do not deploy or execute these files until you verify their origin and intended values with the service provider.

## Security and deployment notes

- The service-worker script is obfuscated and includes dynamic remote-code loading behavior. Do not deploy or execute it until its source, remote endpoints, and permissions have been independently verified.
- Do not edit or rename the verification file unless the verification provider instructs you to do so.
- Do not store credentials, API keys, access tokens, or private keys in this repository.
- Test all changes on a staging environment before production deployment.

## Status

This README records the files currently present. It does not certify the safety, ownership, functionality, or production readiness of third-party scripts.