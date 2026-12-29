# Security Policy

Jenkins CI/CD pipelines: SonarQube, Nexus, Slack notifications, Docker to ECR/ECS.

## Reporting a vulnerability

Report vulnerabilities privately using GitHub's private vulnerability reporting for this repository (Security tab -> Report a vulnerability). Do not open a public issue for a suspected vulnerability, and never attach credentials, tokens or personal data to a report - redact first.

Especially in scope:

- Credentials or webhook URLs in pipeline definitions
- Pipelines that deploy unreviewed code or run untrusted input as shell

## Supported versions

The latest code on the default branch is supported. Fixes land there first.
This is a personal project; support is best-effort.
