# Exercise 02 Step 2 — Private Container Created

**Date:** 13 December 2026  
**Status:** Step 2 complete

## What was created

- Storage account: `stseclabkingsley26271`
- Container: `lab-private`
- Anonymous access level: **Private** (no anonymous access)
- Lease state: Available

## How it was done

1. Opened the storage account and scrolled the left menu to **Data storage → Containers**.
2. The only existing container was Azure's own `$logs` container, set to Private.
3. Clicked **+ Add container**.
4. Named the new container `lab-private`.
5. The portal set the anonymous access level to **Private** automatically and showed: "The access level is set to private because anonymous access is disabled on this storage account."
6. Clicked **Create** and verified `lab-private` in the containers list as Private and Available.

## Why this matters

The Step 1 account-level setting (blob anonymous access disabled) acted as a guardrail: it was not possible to accidentally create a public container. This is defence in depth — secure defaults at the account level protect every container created afterwards.

## Next steps

1. Assign `id-sec-lab-reader` the **Storage Blob Data Reader** role only, scoped to this storage account.
2. Verify the assignment with Check access as evidence.

## Safety note

No passwords, access keys, connection strings, subscription IDs, object IDs, or private screenshots are included in this public record.
