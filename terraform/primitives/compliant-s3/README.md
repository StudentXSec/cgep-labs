# Lab 2.3 — Building Your First Compliant Resource (AWS S3)

This Terraform primitive implements security configurations mapped to NIST 800-53 controls SC-28, AU-3, AU-6, CM-6, and AC-3 on an AWS S3 bucket. It implements AES-256 encryption at rest, object versioning, public access restrictions, standardized compliance tags, and server access logging to a dedicated logging bucket. Pre-deployment and post-deployment evidence is captured in JSON format, supplemented by independent AWS CLI verification.

Completed as part of the GRC Engineering Club CGE-P curriculum.
