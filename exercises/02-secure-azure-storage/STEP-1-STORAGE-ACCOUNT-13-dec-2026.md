# Exercise 02 Step 1 — Secure Storage Account Created

**Date:** 13 December 2026  
**Status:** Step 1 complete

## What was created

- Storage account: `stseclabkingsley26271`
- Resource group: `rg-portfolio-lab-01`
- Location: France Central (an allowed deployment region for the Azure for Students subscription)
- Performance: Standard
- Replication: Locally redundant storage (LRS), chosen to protect student credit
- Account kind: StorageV2 (general purpose v2)
- Provisioning state: Succeeded
- Tag: `Project = cloud-security-portfolio`

## Security settings applied

- Secure transfer required: **Enabled**
- Blob anonymous access: **Disabled** — containers cannot be made public
- Storage account key access: **Disabled** — identity-based access only, no shared keys
- Default to Microsoft Entra authorization in the Azure portal: **Enabled**
- Minimum TLS version: **1.2**
- Permitted scope for copy operations: storage accounts in the same Microsoft Entra tenant only
- Public network access: enabled from all networks for this lab so the portal can be used; anonymous access remains disabled and authentication is still required
- Private endpoint: not added, to avoid extra cost in the student lab
- Defender for Storage: disabled, to avoid extra cost in the student lab

## Data protection

- Blob soft delete: **Enabled**, 7-day retention
- Container soft delete: **Enabled**, 7-day retention
- Classic file share soft delete: **Enabled**, 7-day retention
- Blob versioning: **Enabled**
- Point-in-time restore: disabled
- Blob change feed: disabled
- Version-level immutability support: disabled

## Encryption

- Encryption type: Microsoft-managed keys (MMK)
- Customer-managed key support: blobs and files only
- Infrastructure encryption: **Enabled** (second encryption layer)

## Why this matters

This demonstrates secure-by-default cloud storage: encrypted in transit and at rest, no anonymous public access, no shared-key access, identity-based authorization, recoverability through soft delete and versioning, and cost-aware choices (Standard + LRS) for a student subscription.

## Next steps

1. Create a private container.
2. Assign `id-sec-lab-reader` the **Storage Blob Data Reader** role only, scoped to this storage account.
3. Verify the assignment with Check access as evidence.

## Safety note

No passwords, access keys, connection strings, subscription IDs, object IDs, or private screenshots are included in this public record.
