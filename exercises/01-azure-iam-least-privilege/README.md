# Exercise 01 — Azure IAM Least Privilege with Microsoft Entra ID

## Objective

Prove that a user can do their job in Azure with least-privilege access only — no standing Owner or Contributor access, no shared admin account.

## Scenario

A new team member needs to read resources and raise support tickets in one resource group, and nothing else. I set up that access in Microsoft Entra ID and Azure RBAC, tested it, and then removed anything broader.

## What I built

- A dedicated resource group for the test: `rg-portfolio-lab-01`
- A Microsoft Entra ID security group: `sec-lab-readers`
- A test user added to that group only
- Role assignment at resource-group scope only: Reader
- No subscription-level assignment
- No standing privileged role for the test user

## Steps

1. Created the resource group in Azure, in one region, with a clear name and tags.
2. Created the Entra ID security group `sec-lab-readers`.
3. Added the test user to that group.
4. Assigned the Reader role to the group, scoped to `rg-portfolio-lab-01` only.
5. Signed in as the test user and confirmed: resources could be viewed, but no resource could be created, changed or deleted.
6. Attempted a write action as the test user and confirmed it was denied.
7. Checked the role assignment in Azure and confirmed there was no subscription-level assignment.
8. Recorded the result and removed the test assignment at the end of the lab.

## Controls applied

- Least privilege: Reader only, at resource-group scope, not subscription scope.
- Group-based access: access is given to a group, not directly to a person, so it can be reviewed and revoked in one place.
- Separation: the test user is separate from my admin account.
- No standing admin: no Owner or Contributor role was left in place for this task.
- Clean-up: test access was removed after the lab, so nothing is left open.

## Evidence to capture

- Screenshot: role assignment showing Reader, scope `rg-portfolio-lab-01`, assigned to `sec-lab-readers`.
- Screenshot: test user sign-in showing read-only view.
- Screenshot / note: denied write attempt.
- Note: date, region, and the exact role and scope used.

No secrets, passwords, keys or personal data are included in this repository.

## What I learned

- Role scope matters as much as the role name: Reader at subscription level is very different from Reader at resource-group level.
- Group-based assignment makes review and removal much simpler than direct user assignment.
- Testing the denial is as important as testing the access — it proves the control works.

## Next step

Exercise 02: build a secure Azure landing zone on top of this — a hub network, segmented subnets, NSG rules, and Defender for Cloud enabled, with the same least-privilege identity model.
