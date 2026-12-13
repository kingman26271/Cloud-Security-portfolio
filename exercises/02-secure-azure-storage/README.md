# Exercise 02 — Secure Azure Storage

**Status:** Planned on 13 December 2026. Not started yet.

## Goal

Create an Azure storage account that is private and secure by default, then prove that only the managed identity from Exercise 01 (`id-sec-lab-reader`) has least-privilege read access to the data.

This exercise builds on Exercise 01 (Azure IAM Least Privilege) and demonstrates data protection, encryption in transit, private storage, and least-privilege data access.

## Environment

- **Subscription:** Azure for Students
- **Resource group:** `rg-portfolio-lab-01`
- **Region:** France Central (confirmed as an allowed deployment region for this subscription in Exercise 01)
- **Identity:** `id-sec-lab-reader` (user-assigned managed identity from Exercise 01)

## Planned steps

1. Create a storage account in France Central inside `rg-portfolio-lab-01`, with a globally unique name.
2. Secure it by default:
   - Public blob access: **off**
   - Minimum TLS version: **TLS 1.2**
   - Secure transfer required: **on**
3. Enable **soft delete** so deleted blobs/containers can be recovered.
4. Create a private container, for example `lab-private`.
5. Assign `id-sec-lab-reader` the **Storage Blob Data Reader** role only, scoped to the storage account.
6. Verify with **Access control (IAM) → Check access**, as in Exercise 01 Step 3, and record the evidence.
7. Record each completed step in this folder, with dates and outcomes.
8. Clean up lab resources when no longer needed, to protect student credit.

## Security principles demonstrated

- **Least privilege:** data-plane read access only, scoped to one storage account.
- **Secure by default:** no public access, modern TLS, HTTPS only.
- **Recovery:** soft delete protects against accidental or malicious deletion.
- **Evidence:** Check access verification recorded in the portfolio.

## Safety rules

- No passwords, keys, connection strings, object IDs, or subscription IDs in this public repository.
- No real personal or confidential data in the lab container.
- Screenshots with account details stay in private learning records, not in GitHub.
