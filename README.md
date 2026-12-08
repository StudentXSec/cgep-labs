# GRC Engineering Labs

Hands-on implementations of cloud security, infrastructure as code (IaC), compliance automation, and technical control verification.

## Project Overview

This repository documents my practical work through the GRC Engineering Club's CGE-P curriculum, focusing on the intersection of cloud infrastructure, security engineering, and governance, risk, and compliance (GRC).

The objective is to translate security requirements into reusable, testable, and verifiable infrastructure configurations.

## Technologies & Frameworks

- Amazon Web Services (AWS)
- Google Cloud Platform (GCP)
- HashiCorp Terraform
- Identity and Access Management (IAM)
- Git & GitHub
- Bash / Zsh
- JSON & jq
- NIST SP 800-53

## Completed Labs

### Lab 2.3 — Compliant AWS S3 Infrastructure

Implemented an AWS S3 storage configuration with security controls embedded directly into infrastructure as code.

**Key implementations:**

- Server-side encryption (AES-256)
- Bucket versioning
- Public access prevention
- Server access logging
- Standardized resource tagging
- Independent verification using AWS CLI
- Machine-readable compliance evidence

**Resources:**
- [Technical Implementation](terraform/primitives/compliant-s3/)
- [Compliance Evidence](evidence/lab-2-3/)

### Lab 2.4 — Reusable GCP Compliance Module

Implemented a reusable Terraform module that standardizes Google Cloud Storage security configurations and enforces environment-specific compliance requirements.

**Key implementations:**

- Customer-managed encryption keys (CMEK)
- Automated 90-day key rotation configuration
- Uniform bucket-level access
- Public access prevention
- Object versioning
- Mandatory resource labels
- Environment-specific retention requirements
- Preventive control enforcement through input validation
- Negative testing of noncompliant configurations
- Independent verification using Google Cloud CLI

**Resources:**
- [Reusable Terraform Module](terraform/modules/compliant-gcs-bucket/)
- [Development Configuration](terraform/primitives/compliant-gcs/)
- [Production Configuration](terraform/primitives/compliant-gcs-prod/)
- [Negative Test Configuration](terraform/primitives/compliant-gcs-negative/)
- [Compliance Evidence](evidence/lab-2-4/)

## Security Control Alignment

| Control Area | NIST SP 800-53 | Implementation |
|---|---|---|
| Access Enforcement | AC-3 | Public access restrictions |
| Cryptographic Key Management | SC-12 | Customer-managed encryption keys |
| Cryptographic Protection | SC-13 | Encryption configuration |
| Protection of Information at Rest | SC-28 | Storage encryption |
| Configuration Settings | CM-6 | Standardized security configurations |
| Audit Record Content | AU-3 | Access logging configuration |
| Audit Record Retention | AU-11 | Storage retention requirements |

These mappings demonstrate alignment with selected control objectives rather than full organizational compliance.

## Engineering Methodology

1. Identify security and compliance requirements.
2. Translate requirements into infrastructure as code.
3. Validate infrastructure configurations.
4. Test preventive controls where applicable.
5. Deploy approved configurations in a controlled lab environment.
6. Independently verify deployed security configurations.
7. Collect and document compliance evidence.
8. Decommission lab infrastructure and revoke temporary credentials.

## Evidence Handling & Limitations

Evidence includes Terraform plans, state snapshots, configuration attestations, negative test results, and cloud API verification outputs.

Selected identifiers are sanitized where documented. Credentials and local authentication files are excluded from version control.

These implementations are educational lab exercises. Configuration verification does not establish continuous control effectiveness or full regulatory compliance.

Production configurations in Lab 2.4 were validated through Terraform planning but were not deployed.

## Professional Development

This repository is an ongoing record of practical development across:

- Cloud infrastructure and security engineering
- Identity and access management
- Infrastructure as code
- Compliance as code
- Security automation
- Technical control testing and evidence collection

Additional implementations will be documented as the curriculum progresses.

## Acknowledgments

These labs are completed as part of the [GRC Engineering Club](https://github.com/GRCEngClub) CGE-P curriculum.

The original curriculum and instructional materials are credited to their respective authors.

