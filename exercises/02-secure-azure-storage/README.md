# Exercise 02 — Secure Azure Storage

**Status:** Completed on 13 December 2026 (Steps 1–4).

## Goal

Create an Azure storage account that is private and secure by default, then prove that only the managed identity from Exercise 01 (`id-sec-lab-reader`) has least-privilege read access to the data.

This exercise builds on Exercise 01 (Azure IAM Least Privilege) and demonstrates data protection, encryption in transit, private storage, and least-privilege data access.

## Environment

- **Subscription:** Azure for Students
- **Resource group:** `rg-portfolio-lab-01`
- **Region:** France Central (confirmed as an allowed deployment region for this subscription in Exercise 01)
- **Storage account:** `stseclabkingsley26271`
- **Identity:** `id-sec-lab-reader` (user-assigned managed identity from Exercise 01)

## Completed steps

1. [Step 1 — Secure storage account](STEP-1-STORAGE-ACCOUNT-13-dec-2026.md): created in France Central, Standard/LRS; anonymous access disabled, storage account key access disabled, Microsoft Entra authorization by default, minimum TLS 1.2, secure transfer required, soft delete (7 days) and versioning enabled, infrastructure encryption enabled.
2. [Step 2 — Private container](STEP-2-PRIVATE-CONTAINER-13-dec-2026.md): `lab-private`, anonymous access level Private (forced private by the account setting).
3. [Step 3 — Storage Blob Data Reader](STEP-3-DATA-READER-13-dec-2026.md): `id-sec-lab-reader` given read-only data access, scoped to this storage account only.
4. [Step 4 — Check access evidence](STEP-4-CHECK-ACCESS-13-dec-2026.md): Role assignments (2) — Reader inherited from the resource group, Storage Blob Data Reader on this resource; Deny assignments (0).

## Security principles demonstrated

- **Least privilege:** data-plane read access only, scoped to one storage account.
- **Secure by default:** no anonymous access, identity-based access instead of account keys, modern TLS, HTTPS only.
- **Recovery:** soft delete and versioning protect against accidental or malicious deletion.
- **Evidence:** Check access verification recorded in the portfolio.

## Safety rules

- No passwords, keys, connection strings, object IDs, or subscription IDs in this public repository.
- No real personal or confidential data in the lab container.
- Screenshots with account details stay in private learning records, not in GitHub.
