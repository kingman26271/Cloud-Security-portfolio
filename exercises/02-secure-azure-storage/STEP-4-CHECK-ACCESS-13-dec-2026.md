# Exercise 02 — Step 4: Check access evidence (13 December 2026)

## Objective
Prove, from the Azure portal, exactly what access the managed identity `id-sec-lab-reader` has on storage account `stseclabkingsley26271` — and that it has no more than intended.

## What was done
1. Opened `stseclabkingsley26271` → **Access Control (IAM)** → **Check access** tab.
2. Clicked the blue **Check access** button; the panel opened on the right.
3. Selected **Managed identity** (not User, group, or service principal). Subscription showed **Azure for Students**.
4. Opened the Managed identity dropdown → **User-assigned managed identity (1)** → clicked `id-sec-lab-reader`.

## Evidence
**id-sec-lab-reader assignments — stseclabkingsley26271**

- **Role assignments (2)**
  - **Reader** — "View all resources, but does not allow you to make any changes" — Scope: **Resource group (Inherited)** — Condition: **None**
  - **Storage Blob Data Reader** — "Allows for read access to Azure Storage blob containers and data" — Scope: **This resource**
- **Deny assignments (0)**

## Conclusion
- On this storage account the identity has exactly two read-only roles: management-plane **Reader** inherited from `rg-portfolio-lab-01` (Exercise 01), and data-plane **Storage Blob Data Reader** scoped to this storage account only (Exercise 02 Step 3).
- No write, delete, or settings-change access. No subscription-wide access.
- Combined with the account settings from Step 1 (anonymous access disabled, storage account key access disabled, Microsoft Entra authorization by default, minimum TLS 1.2, secure transfer required, soft delete and versioning enabled) and the private container `lab-private` from Step 2, this completes Exercise 02: secure-by-default storage with identity-based, read-only, least-privilege data access — verified with evidence.

## Exercise 02 status
Steps 1–4 complete on 13 December 2026:
1. Secure storage account created (France Central, Standard/LRS).
2. Private container `lab-private` created.
3. Storage Blob Data Reader assigned to `id-sec-lab-reader`, this account only.
4. Check access evidence captured (this file).

## Safety note
No passwords, keys, connection strings, subscription IDs, object IDs, or private screenshots are included in this record.
