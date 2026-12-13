# Exercise 01 — Step 3: Check Access Evidence

**Date:** 13 December 2026

## Objective

Verify, using Azure's **Check access** view, that the user-assigned managed identity `id-sec-lab-reader` has only the intended least-privilege access on resource group `rg-portfolio-lab-01`.

## Steps taken

1. Opened `rg-portfolio-lab-01` → **Access control (IAM)**.
2. Opened the **Check access** tab and clicked **Check access**.
3. Selected **Managed identity**.
4. Confirmed the subscription was **Azure for Students**.
5. Selected **User-assigned managed identity (1)**.
6. Selected `id-sec-lab-reader`.

## Evidence observed

The portal showed **id-sec-lab-reader assignments - rg-portfolio-lab-01** with:

- **Role assignments (1)**
- **Role:** Reader
- **Description:** View all resources, but does not allow changes
- **Scope:** This resource (the `rg-portfolio-lab-01` resource group)
- **Condition:** None
- **Deny assignments (0)**

## Conclusion

The identity has **one role only — Reader** — scoped to `rg-portfolio-lab-01`. It can view resources in that resource group but cannot make changes. No write access and no subscription-wide access were granted. This confirms least privilege for Exercise 01.

## Safety note

No passwords, keys, secrets, object IDs, or subscription IDs are included in this record.
