# Status — 12 December 2026

## Exercise 01 — Azure IAM Least Privilege

**Step 1 is complete.**

### What was resolved

- Signed in to the Azure portal with the school account.
- Confirmed the correct directory was selected: University of Greater Manchester.
- Checked Subscriptions. At first, no subscription was displayed.
- Found the cause: the portal filter was set to **Filtered (0 of 1)**, so the subscription existed but was hidden.
- Selected **All subscriptions (1 of 1)** and applied the change.
- Confirmed the subscription **Azure for Students** was listed with role **Owner** and status **Active**.

### Step 1 completed

Created the resource group for the lab:

- Resource group: `rg-portfolio-lab-01`
- Subscription: Azure for Students
- Region: UK South

After refreshing the Resource groups page, `rg-portfolio-lab-01` was visible in the list with location **UK South**.

### Next step

Step 2: create the Microsoft Entra ID security group `sec-lab-readers`.

No passwords, keys, secrets or subscription IDs are included in this repository.
