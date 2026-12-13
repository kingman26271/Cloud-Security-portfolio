# Status — 13 December 2026

## Exercise 01 — Azure IAM Least Privilege

**Adapted Step 2 is complete.**

### Why Step 2 was adapted

The original Step 2 was to create the Microsoft Entra ID security group `sec-lab-readers`. Opening Microsoft Entra ID in the University of Greater Manchester tenant returned “You don't have access” (error 401), because students do not administer the university identity directory.

Step 2 was therefore adapted inside the Azure for Students subscription: create a user-assigned managed identity and give it **Reader only** at the resource-group scope.

### Region policy block and fix

Creating the managed identity first failed validation in **UK South** and then in **East US** with `RequestDisallowedByAzure`. The subscription policy only allows deployment to certain regions.

Checked **Policy → Authoring → Assignments → Allowed resource deployment regions**. The allowed locations included Spain Central, France Central and Austria East. **France Central** was selected, validation passed, and the deployment completed.

### Adapted Step 2 completed

- Managed identity: `id-sec-lab-reader`
- Type: User-assigned managed identity
- Resource group: `rg-portfolio-lab-01`
- Identity region: France Central
- Subscription: Azure for Students
- Role assigned: **Reader**
- Assignment scope: `rg-portfolio-lab-01` only
- Verified in Access control (IAM) → Role assignments as **Reader — Managed identity — Scope: This resource — Active Permanent**

Reader allows viewing resources in the resource group but does not allow changes. No subscription-wide access and no write access were granted.

### Lessons learned

- Identity administration and subscription resource administration are separate: owning a subscription resource group does not grant Entra ID directory administration in a university tenant.
- Azure Policy can restrict which regions a subscription may deploy to; checking the policy assignment is better than guessing regions.
- Least privilege means the narrowest role at the narrowest scope: Reader on one resource group, not Contributor or Owner on the subscription.

### Next step

Record the evidence and decide the next exercise, keeping the same least-privilege approach. Clean up lab resources when they are no longer needed.

No passwords, keys, secrets, object IDs or subscription IDs are included in this repository.
