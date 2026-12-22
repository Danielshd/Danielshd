# Hi, I'm Daniel 👋

**IT Systems & Identity Engineer** · Tel Aviv

I automate identity, SaaS and cloud administration so access is right by default and big changes are safe to run.

- 🔐 **Identity & access:** Okta (SSO, SAML, SCIM, group rules), Entra ID, Google Workspace, GitHub Enterprise
- ☁️ **Cloud & IaC:** AWS, GCP, Terraform, Docker, Kubernetes, Helm, Argo CD
- ⚙️ **Automation:** Python (REST APIs), Bash, Ansible, GAM, SOAR workflows, GitHub Actions
- 🤖 **AI tooling:** MCP servers that give AI assistants safe, read-only access to IT admin systems

## What I work on (1,000+ user environment)

- **Joiner / mover / leaver automation** across the identity provider, Google Workspace and SaaS apps
- **Large admin changes run safely:** shared-drive consolidation with permissions preserved and a verify-before-delete gate
- **SaaS security:** tenant-wide blocking of unapproved third-party OAuth apps, with existing tokens revoked
- **Least-privilege access models:** identity-provider groups → GitHub teams → scoped repository access
- **MFA enforcement** for cloud admin portals, with a break-glass process
- **Internal tools:** AI-assistant integrations, an asset inventory, account-cleanup scripts (dry run by default, typed confirmation)

## Featured projects

**Identity, access and IT automation**

| Project | What it does | Built with |
| --- | --- | --- |
| [it-admin-mcp](https://github.com/Danielshd/it-admin-mcp) | Read-only MCP server: an AI assistant answers helpdesk and security questions from Okta, Jamf and Freshservice | Python, MCP SDK, httpx, Docker |
| [okta-jit-access](https://github.com/Danielshd/okta-jit-access) | Just-in-time access: request an Okta group in Slack, manager approves, access expires automatically | FastAPI, SQLite, Slack, Okta API |
| [saas-offboarding](https://github.com/Danielshd/saas-offboarding) | Offboard a person across Okta, Google Workspace, Slack, Atlassian and GitHub with a plan, confirmation and audit log | Python, Admin SDK, SCIM, GraphQL |
| [github-access-auditor](https://github.com/Danielshd/github-access-auditor) | Least-privilege audit of a GitHub org: catch-all teams, outside collaborators, admin sprawl, changes since the last run | Python, GitHub REST API |
| [gws-drive-migrator](https://github.com/Danielshd/gws-drive-migrator) | Safely consolidate Google shared drives: dry run, permission re-grant, verification gate before delete | Python, Drive API v3 |
| [it-asset-inventory](https://github.com/Danielshd/it-asset-inventory) | Who has which laptop: lifecycle rules, history, CSV import/export, web page | FastAPI, SQLite, Jinja2 |

**Linux, DevOps and cloud**

| Project | What it does | Built with |
| --- | --- | --- |
| [flask-eks-cicd](https://github.com/Danielshd/flask-eks-cicd) | CI/CD for a Flask service on EKS: the image that passes the vulnerability scan is the image that ships, deployed by digest | GitHub Actions, Docker, Trivy, Helm, Argo CD, OIDC |
| [linux-ops-lab](https://github.com/Danielshd/linux-ops-lab) | One Ubuntu server run like production: hardening, systemd, nginx, Prometheus/Grafana alerting, backups that report to monitoring | Ansible, Molecule, Terraform, Bash, Prometheus |
| [terraform-aws-modules](https://github.com/Danielshd/terraform-aws-modules) | Secure-by-default AWS modules: SSM instead of SSH, flow logs, KMS, a security scan that fails the build | Terraform, Checkov, GitHub Actions, OIDC |

## Certifications

DevOps Engineer Certificate (TESI / ICCP, 2026) · Microsoft Azure Fundamentals AZ-900 (2025)

## Contact

[LinkedIn](https://www.linkedin.com/in/daniel-shaday) · danielsheydayi@gmail.com
