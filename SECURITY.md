# Security Policy — MercadoLab

[English](SECURITY.md) | [Português (Brasil)](SECURITY.pt-BR.md)

## Supported versions

MercadoLab requires Python 3.11 or later. The project is not yet published on PyPI. During this development phase, security support covers only the current state of the official repository's `main` branch. Old commits, forks, experimental versions and discontinued branches do not receive security fixes.

## Threat model

MercadoLab is primarily intended for research, teaching and computational experimentation. Its core does not automatically perform network communication, external persistence, remote code loading, privileged system calls or reading of user-supplied files. Scenarios and extensions may use files, optional libraries or external integrations; their security also depends on the user's code and dependencies. The core's principal risk surface concerns input validation, simulation-state consistency and resource consumption.

## Potential vulnerabilities

Report invalid orders or values that compromise simulation state; inconsistencies among orders, trades, cash and positions; bypasses of financial or trading validation; uncontrolled memory or processing caused by crafted inputs; unintended data exposure; vulnerabilities in distributed mandatory or optional dependencies; and ambiguous public contracts that allow undocumented unsafe behaviour.

Problems caused solely by user-written strategies, scenarios or integrations are not necessarily core vulnerabilities. Missing validation or incorrect public contracts should nevertheless be reported.

## Reporting vulnerabilities

Do not disclose potential vulnerabilities in public issues. Prefer the private reporting channel at <https://github.com/Hargenx/mercadolab/security/advisories>. If **Report a vulnerability** is unavailable, email <raphael.mauricio@gmail.com>.

Include, when possible:

- a description and potential impact;
- the declared version (`pip show mercadolab`);
- the commit (`git rev-parse HEAD`);
- Python version and operating system;
- a minimal example or reproduction steps;
- required conditions and known mitigation options.

Do not include credentials, tokens, unnecessary personal data or confidential information.

## Disclosure policy

The maintainer handles reports through initial acknowledgement within 14 business days, impact assessment and reproduction, requests for further information if needed, preparation and validation of a fix or mitigation, and coordinated disclosure after a fix is available. For reproducible issues requiring a project change, the target is 15–45 business days for a fix or mitigation, subject to complexity, impact and maintainer availability. Please keep technical details private until coordinated disclosure. Confirmed vulnerabilities may be documented in GitHub Security Advisories, `CHANGELOG.md` and corrected release notes.

## Final notes

MercadoLab is not a mission-critical production system. It is primarily a research, teaching and experimentation tool. Clear contracts, predictability and traceability nevertheless remain important. Thank you for helping keep the project secure and reliable.
