# Status — 11 December 2026

## Exercise 01 — Azure IAM Least Privilege

**Step 1 is blocked for now, not failed.**

What Kingsley found in the Azure portal on 11 December 2026, signed in as kingman26271@gmail.com:

- Portal sign-in worked after re-signing in, but an earlier attempt showed: portal encountered an issue while attempting to retrieve access token, and user account does not exist in tenant.
- Cost Management + Billing / Billing scope showed: none of the entries matches the given filters. No billing scope was listed.
- Dashboard showed no subscription or billing alert.
- No resource group could be created yet, because there is no active Azure subscription visible on this account.

**Next check:** open Subscriptions in the Azure portal and see if any subscription is listed, and what its status is. If none is listed, a subscription needs to be set up — for example an Azure free account / free trial — before Step 1 can be done.

**Portfolio status:** README and Exercise 01 guide are already in GitHub. The practical lab work is waiting on Azure access, not on GitHub.
