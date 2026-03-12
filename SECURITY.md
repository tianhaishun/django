# Security Policy

This repository uses this file as the canonical entry point for security
reporting and process details.

For Django's complete security policy and release handling details, see
`docs/internals/security.txt` and the online policy page:
https://www.djangoproject.com/security/

## Reporting a Vulnerability

Please report suspected vulnerabilities privately by email to:

- **security@djangoproject.com**

Do **not** open public issues or tickets for unpatched vulnerabilities.

## What to Include in a Report

Please include as much of the following as possible:

- A clear description of the issue and affected component.
- A minimal, runnable proof of concept (project or snippet).
- Reproduction steps, including required settings/environment.
- Impact assessment (confidentiality, integrity, availability).
- Suspected affected Django versions and deployment conditions.

## Response SLA

The security team aims to:

- Acknowledge receipt within **3 working days**.
- Continue investigation and follow up as needed.
- Resolve reports within an industry-standard target of **90 days** when
  feasible, with high-severity issues handled as a priority.

## Supported Versions

Security support follows Django's supported release policy:

- The `main` branch (development version) receives security fixes.
- The two most recent feature release series receive security support.
- Long-term support (LTS) releases receive security updates for their defined
  support window.

For authoritative and current details, see:
`docs/internals/security.txt` (section "Supported versions") and
https://www.djangoproject.com/download/.

## Public Disclosure Principles

Django follows coordinated, responsible disclosure:

- Reports are handled privately until a fix is available.
- Security releases include public advisories and CVE information as applicable.
- Disclosure timing balances user safety, fix availability, and ecosystem
  coordination.

## Additional References

- Detailed policy and workflow:
  `docs/internals/security.txt`
- Website policy landing page:
  https://www.djangoproject.com/security/
