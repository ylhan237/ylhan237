<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ylhan237/ylhan237/main/assets/hero-dark.svg">
  <img width="100%" src="https://raw.githubusercontent.com/ylhan237/ylhan237/main/assets/hero-light.svg" alt="Ylhan Fouossue Yemzeue, DevOps and cloud engineer. Pipeline: commit, test, scan, sign, publish.">
</picture>
</p>

> [!IMPORTANT]
> **Je cherche une alternance DevOps / Cloud à partir de février 2027**, pour 2 ans, dans le cadre de mon Master of Science à Epitech.<br>Looking for a 2-year DevOps / Cloud apprenticeship in France, starting February 2027.

[![Email](https://img.shields.io/badge/Email_me-c77700?style=for-the-badge)](mailto:ylhanfouossue@gmail.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ylhanfouossue) [![Portfolio](https://img.shields.io/badge/Portfolio-10213a?style=for-the-badge)](https://portfolio-ylhan.vercel.app)

I hold an engineering degree in systems, networks and telecommunications, and I have worked as a cloud engineer at **EKINO** and a DevOps engineer at **SSN**. The pipeline above is the real one from my [birth registration platform](https://github.com/ylhan237/gestion-naissances/blob/main/.github/workflows/ci.yml).

## Selected work

### [Birth registration platform](https://github.com/ylhan237/gestion-naissances)

[![CI](https://github.com/ylhan237/gestion-naissances/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ylhan237/gestion-naissances/actions/workflows/ci.yml)

A demo platform for a town hall in Cameroon. Parents declare a birth online, the town hall reviews it, and the certificate comes out as a PDF with a verifiable QR code. I built the application and everything that ships it.

- **Tested for real:** back-end tests run against an actual PostgreSQL, and Playwright walks through the full user journeys in a browser.
- **Secure by default:** a fixable high or critical vulnerability fails the pipeline. Published images carry an SBOM and signed provenance.
- **Honest about failure:** every notable bug gets a [post-mortem](https://github.com/ylhan237/gestion-naissances/blob/main/docs/POSTMORTEM.md) with its root cause.
- **Next:** my own Kubernetes cluster, then AWS EKS.

`Java 21` `Spring Boot` `React` `TypeScript` `PostgreSQL` `Docker` `GitHub Actions` `Trivy`

### [IncidentOps](https://github.com/ylhan237/incidentops)

<a href="https://github.com/ylhan237/incidentops"><img width="100%" src="https://raw.githubusercontent.com/ylhan237/incidentops/main/docs/screenshots/dashboard.png" alt="IncidentOps dashboard showing incident counts, the incident list and a creation form"></a>

A serverless incident tracker on AWS, provisioned entirely with Terraform.

- **No permanent AWS keys:** GitLab CI/CD authenticates through OIDC, with separate IAM roles for plan and apply.
- **Private by design:** the S3 bucket is only reachable through CloudFront.
- **Observable:** CloudWatch alarms fire on Lambda errors and API 5xx responses.

`Lambda` `API Gateway` `DynamoDB` `CloudFront` `Terraform` `GitLab CI/CD` `Python`

### [CRM DevOps platform](https://github.com/ylhan237/CRM-devops-platform)

I took an existing CRM made of 7 Spring Boot microservices and gave it a delivery chain: CI, releases, Helm chart, Kubernetes manifests and Terraform for Azure.

- **Found and fixed security flaws on the way:** [password hashes and reset tokens returned over HTTP](https://github.com/ylhan237/CRM-devops-platform/pull/10), and [profile photos accessible across accounts](https://github.com/ylhan237/CRM-devops-platform/pull/13) (IDOR).
- **Current state:** the infrastructure code is written, but not yet deployed to a live cluster.

`Kubernetes` `Helm` `Terraform` `Azure` `GitHub Actions` `Spring Boot` `Angular`

**Also worth a look:** [five EC2 servers from zero to Nginx](https://github.com/ylhan237/aws-terraform-ansible-nginx) with Terraform, Ansible and GitHub Actions. SSH is only opened to the CI runner's IP address during deployment.

## Merged into other people's projects

| Project | What I contributed |
| --- | --- |
| [ekino/docker-buildbox #2023](https://github.com/ekino/docker-buildbox/pull/2023) | A new Prowler + AWS CLI v2 image for CI jobs, built for AMD64 and ARM64, with Dependabot updates |
| [apowerb/apowerb #139](https://github.com/apowerb/apowerb/pull/139) | Azure AI Foundry model support, with regression tests and documentation |

## Experience

**Cloud Engineer, EKINO** · Pantin, France · May to October 2026<br>Migrated cloud security auditing from CloudSploit to Prowler. Built the GitLab pipeline that audits several AWS accounts and sends findings to DefectDojo through Python scripts.

**DevOps Engineer, SSN** · Yaoundé, Cameroon · May to August 2025<br>Designed an AWS architecture on ECS Fargate with Terraform. Packaged 3 services into images under 15 MB with no critical vulnerabilities, and set up Datadog tracing, correlated logs and a 99.5% SLO.

## Toolbox

<img src="https://skillicons.dev/icons?i=aws,azure,terraform,ansible,docker,kubernetes,githubactions,gitlab,linux,python,java,spring,react,ts,go&perline=15" alt="AWS, Azure, Terraform, Ansible, Docker, Kubernetes, GitHub Actions, GitLab, Linux, Python, Java, Spring, React, TypeScript, Go">

- **Security:** Prowler, Trivy, DefectDojo, OIDC, least-privilege IAM
- **Observability:** Datadog, CloudWatch, Prometheus, Grafana
- **Certified:** HashiCorp Terraform Associate (004) · Cisco CCNA (200-301) · ISC2 Certified in Cybersecurity
- **In progress:** AWS Solutions Architect
- **Languages:** French (C2) · English (C1)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ylhan237/ylhan237/output/github-contribution-grid-snake-dark.svg">
  <img width="100%" src="https://raw.githubusercontent.com/ylhan237/ylhan237/output/github-contribution-grid-snake.svg" alt="Snake eating my GitHub contribution graph">
</picture>
