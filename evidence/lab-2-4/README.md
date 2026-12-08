# Lab 2.4 — Compliance Evidence

## Objective

Demonstrate reusable security controls, environment-specific compliance requirements, preventive input validation, and independent cloud configuration verification using Terraform and Google Cloud.

## Evidence Inventory
| Artifact | Purpose |
|---|---|
| dev-plan.json | Planned development infrastructure |
| dev-state.json | Recorded deployed infrastructure configuration |
| dev-attestation.json | Computed compliance attestation |
| prod-plan.json | Planned production configuration with 365-day retention |
| negative-test.txt | Rejection of noncompliant production retention |
| gcp-bucket-verification.json | Independent storage security configuration verification |
| gcp-kms-verification.json | Independent cryptographic key configuration verification |
| gcp-kms-iam-verification.json | Independent key-level IAM policy verification |
## Verification Results

- Customer-managed encryption key configured.
- 90-day automatic key rotation configured.
- Public access prevention enforced.
- Uniform bucket-level access enabled.
- Object versioning enabled.
- Development retention configured for 30 days.
- Required compliance labels present.
- Key-level cryptographic permissions assigned to the GCS service agent.
- Noncompliant production retention rejected during planning.

Production infrastructure was planned but not deployed.

## Evidence Handling

Published evidence contains a synthetic GCP project number (999999999999) to minimize unnecessary disclosure of infrastructure identifiers. Original evidence was preserved privately. Published JSON files were validated after sanitization.

These artifacts demonstrate configuration-level control verification and preventive validation, not comprehensive regulatory compliance or continuous operational effectiveness.
