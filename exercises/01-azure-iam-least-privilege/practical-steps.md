# Exercise 01 — Practical Steps

Build this one step at a time. Do Step 1, check it, then move to Step 2.

Use your own Azure test account / tenant. Do not use production data, and do not put passwords, keys or secrets in this repository.

## Step 1 — Create the resource group

**Portal:**
1. Sign in to the Azure portal.
2. Search for `Resource groups` and open it.
3. Click `+ Create`.
4. Subscription: choose your test subscription.
5. Resource group name: `rg-portfolio-lab-01`
6. Region: choose one, for example `UK South`.
7. Click `Review + create`, then `Create`.

**Azure CLI:**
```bash
az group create --name rg-portfolio-lab-01 --location uksouth --tags project=portfolio exercise=01
```

**Check:** The group `rg-portfolio-lab-01` appears in Resource groups, with no resources in it yet.

## Step 2 — Create the Entra ID security group

**Portal:**
1. Search for `Microsoft Entra ID` and open it.
2. Go to `Groups` > `+ New group`.
3. Group type: Security.
4. Group name: `sec-lab-readers`
5. Membership type: Assigned.
6. Click `Create`.

**Azure CLI:**
```bash
az ad group create --display-name sec-lab-readers --mail-nickname sec-lab-readers --description "Lab readers for Exercise 01"
```

**Check:** The group `sec-lab-readers` exists, with no members yet.

## Step 3 — Add a test user to the group

1. In Entra ID, create or choose a test user — do not use your admin account.
2. Open `sec-lab-readers` > `Members` > `+ Add members`.
3. Select the test user and add them.

**Check:** The test user is listed as a member of `sec-lab-readers` only.

## Step 4 — Give the group Reader access, at resource-group scope only

**Portal:**
1. Open `rg-portfolio-lab-01`.
2. Go to `Access control (IAM)` > `+ Add` > `Add role assignment`.
3. Role: `Reader`.
4. Assign access to: `User, group, or service principal`.
5. Select `sec-lab-readers`.
6. Review and assign.

**Azure CLI:**
```bash
az role assignment create --role Reader --assignee-object-id <sec-lab-readers-object-id> --resource-group rg-portfolio-lab-01
```

**Check:** In IAM, you see Reader assigned to `sec-lab-readers`, scope is this resource group only. There is no subscription-level assignment.

## Step 5 — Test what the test user can do

1. Sign in to the Azure portal as the test user, in a private / in-private browser window.
2. Open `rg-portfolio-lab-01`.
3. Confirm you can see the resource group and its (empty) contents.
4. Try to create a resource in that group and confirm it is denied.

**Check:** Read works, write is denied. That denial is the proof the control works.

## Step 6 — Record the evidence

Save, with no secrets:
- Screenshot of the IAM page showing Reader, scope `rg-portfolio-lab-01`, assigned to `sec-lab-readers`.
- Screenshot of the test user view, read-only.
- A short note: date, region, role, scope, and that the write attempt was denied.

Add the screenshots to `exercises/01-azure-iam-least-privilege/evidence/` and note them in the README.

## Step 7 — Clean up

1. Remove the test user from `sec-lab-readers`, or remove the role assignment.
2. Delete `rg-portfolio-lab-01` if you are not using it for Exercise 02.
3. Confirm in IAM that no assignment is left behind.

**Done when:** You can show a Reader-only assignment at resource-group scope, a successful read test, a denied write test, and a clean-up with nothing left open.
