# Security and Privacy

Security is a core requirement of Rooted Hearths
and is integrated throughout the development lifecycle.

## Development Security Controls

- Automated frontend testing
- Automated backend integration testing
- GitHub Actions continuous integration
- NuGet dependency auditing
- npm dependency auditing
- Dependabot dependency monitoring
- CodeQL static application security testing
- Protected main branch workflow
- Human-controlled pull request merging
- AI contribution attribution

Secret scanning and push protection are additional
controls that must be verified.

## Planned Application Security

- Secure authentication
- Multi-factor authentication
- Account recovery
- Server-side authorization
- Household-level access control
- Least privilege
- Input validation
- Session protection
- CSRF protection
- Rate limiting
- Audit logging
- Secure API integrations
- Secure file uploads
- Encrypted backups
- Recovery and restoration testing

## Data Privacy

The public repository may contain:

- Source code
- Documentation
- Tests
- Configuration templates
- Fictional demonstration data
- Database migrations

The public repository must never contain:

- Real household records
- Personal photographs
- Passwords
- API keys
- OAuth tokens
- Private calendar subscription URLs
- Encryption keys
- Production database backups
- Private location information

## Cryptography

Established cryptographic libraries and secure
framework functionality must be used.

Cryptographic implementations may be public.
Private encryption keys and credentials must remain
outside version control.

## AI Security

AI functionality must use explicitly authorized tools
and data sources.

AI systems must not receive unrestricted database or
system access.

Sensitive actions must require appropriate authorization
and confirmation.

## Release Requirements

Before production deployment:

- Automated security checks must pass.
- Authorization boundaries must be tested.
- Database and backup restoration must be verified.
- Production secrets must be isolated.
- Remote access must be secured.
- A manual security review must be performed.

## Vulnerability Reporting

Suspected vulnerabilities should be reported privately
to the project maintainer.

Do not publish credentials or private household data
in GitHub issues.

A dedicated vulnerability reporting process will be
established before the first production release.