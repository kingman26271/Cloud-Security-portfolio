# Exercise 02 — Step 3: Storage Blob Data Reader (13 December 2026)

## Objective
Give the managed identity `id-sec-lab-reader` read-only data access to the secure storage account — and nothing more.

## What was done
1. Opened storage account `stseclabkingsley26271` → **Access Control (IAM)**.
2. Clicked **+ Add → Add role assignment**.
3. Searched for and selected **Storage Blob Data Reader** ("Allows for read access to Azure Storage blob containers and data") — deliberately not Contributor, Owner, Delegator, or plain Reader.
4. On the Members tab, chose **Managed identity** and selected `id-sec-lab-reader` (user-assigned managed identity).
5. On **Review + assign**, verified before finishing:
   - **Role:** Storage Blob Data Reader
   - **Scope:** this storage account only (`.../storageAccounts/stseclabkingsley26271`)
   - **Member:** `id-sec-lab-reader` (Managed Identity)
   - **Condition:** None
6. Completed the assignment and verified it in **Role assignments**.

## Evidence
- **Storage Blob Data Reader (1)** — `id-sec-lab-reader` — Managed identity — Scope: **This resource**.
- The identity also still shows **Reader (1)** with scope **Resource group (Inherited)** from Exercise 01 — management-plane read access inherited from `rg-portfolio-lab-01`, as expected.

## Why it matters
- **Least privilege on data:** the identity can read blob containers and data in this one storage account, but cannot write, delete, or change settings.
- **Management plane vs data plane:** Reader (Exercise 01) lets it view resources; Storage Blob Data Reader lets it read the actual blob data. They are separate permissions, granted separately and scoped narrowly.
- Combined with Step 1 (anonymous access disabled, storage account key access disabled, Entra authorization by default, TLS 1.2, secure transfer) and Step 2 (private container `lab-private`), access is identity-based and read-only.

## Next step
- **Check access** evidence for `id-sec-lab-reader` on this storage account.

## Safety note
No passwords, keys, connection strings, subscription IDs, object IDs, or private screenshots are included in this record.
