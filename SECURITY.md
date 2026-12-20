# Security reports and review

Keep sensitive details out of public issues and pull requests. Use **Security → Advisories → Report a vulnerability** if available. Otherwise, request a private contact without posting sensitive details. Include the version, operating system, command and expected boundary using a synthetic fixture. Omit personal paths, private files, live reports and credentials.

## Review guidance

- Use the [threat model](docs/threat-model.md) to distinguish inspection of an unfamiliar tree from verification that runs a trusted project's build and tests.
- Review changes to file traversal, Git invocation and exported data together. Include the affected command or output format. Keep private evidence out of public comments.
