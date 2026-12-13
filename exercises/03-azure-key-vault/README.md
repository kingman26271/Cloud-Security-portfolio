# Exercise 03 — Azure Key Vault: Secrets Management

**Status:** Planned on 13 December 2026. Not started yet.

## Goal

Store a secret safely in Azure Key Vault — never in code or GitHub — and prove that only the managed identity from Exercise 01 can read it, using least-privilege Azure RBAC.

## Environment

- Subscription: Azure for Students
- Resource group: `rg-portfolio-lab-01`
- Planned region: France Central (an allowed deployment region for this subscription)
- Managed identity: `id-sec-lab-reader` (created in Exercise 01)
- Builds on: Exercise 01 (IAM least privilege) and Exercise 02 (secure Azure storage)

## Planned steps

1. Create a Key Vault in France Central inside `rg-portfolio-lab-01`, Standard tier, with a unique name.
2. Secure it: Azure RBAC permission model (not vault access policies), purge protection enabled, soft delete enabled.
3. Assign Key Vault Administrator to the lab owner on the vault only, to manage the vault.
4. Create a dummy lab secret (for example `lab-demo-secret`) with a made-up value — never a real password or key.
5. Assign the managed identity `id-sec-lab-reader` the Key Vault Secrets User role only, scoped to this vault — read secrets, nothing else.
6. Verify the identity's access with Check access and record the evidence.
7. Record each completed step in this folder, with a step-by-step recap and PDF, plus a document of the steps used to update GitHub.
8. Clean up lab resources afterwards if desired, to protect student credit.

## Security principles demonstrated

- Secrets management: secrets belong in Key Vault, not in code, config files, or GitHub.
- Least privilege on data: read-only secret access for one identity, scoped to one vault.
- Azure RBAC permission model instead of legacy access policies.
- Recovery protection: soft delete and purge protection against accidental or malicious deletion.
- Evidence-based verification with Check access.

## Safety rules

- Dummy lab secret value only — never store a real password, key, or connection string for this exercise.
- No passwords, keys, secret values, connection strings, subscription IDs, object IDs, or private screenshots in this public repository.
- Record what was configured and verified, not the secret itself.
