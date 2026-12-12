# Azure Infrastructure with Terraform

Terraform configuration for an Azure environment that includes AKS, Azure Container Registry, Key Vault, storage, and role-based access control.

## Repository layout

- `terraform/` — provider, resource, variable, output, and backend configuration.
- `image/` — screenshots documenting parts of the setup and troubleshooting process.

See [the Terraform guide](terraform/README.md) for prerequisites and the command workflow.

## Safe workflow

Authenticate with the intended Azure account and confirm the active tenant, subscription, and region before planning. From `terraform/`:

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Review the complete plan before applying. Azure resources may incur charges. When finished, review the destroy plan and remove only the resources created for this environment.

## Security and scope

Use least-privilege Azure identities and managed secrets. Do not commit credentials, private keys, sensitive state, or environment-specific secret values. Treat this repository as a technical portfolio project; no customer or production outcome is claimed.
