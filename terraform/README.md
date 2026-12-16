<<<<<<< HEAD
# Azure Infrastructure with Terraform

Terraform configuration for an Azure environment that includes AKS, Azure Container Registry, Key Vault, storage, and role-based access control.

## Repository layout

- `terraform/` — provider, resource, variable, output, and backend configuration.
- `image/` — screenshots documenting parts of the setup and troubleshooting process.

See [the Terraform guide](terraform/README.md) for prerequisites and the command workflow.

## Safe workflow

Authenticate with the intended Azure account and confirm the active tenant, subscription, and region before planning. From `terraform/`:
=======
# Terraform Guide

This directory contains Terraform configuration for the Azure resources in this repository, including AKS, Azure Container Registry, Key Vault, storage, and RBAC.

## Prerequisites

- Terraform installed.
- Azure CLI installed and authenticated.
- An Azure subscription with permissions limited to the resources needed for the exercise.
- Required variables supplied locally; do not commit populated secret files.

Confirm the active Azure account and subscription before continuing.

## Validate and plan

Run these commands from this directory:
>>>>>>> a520ffefb0098bbd1c7dec5811b28c31036808e5

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
```

<<<<<<< HEAD
Review the complete plan before applying. Azure resources may incur charges. When finished, review the destroy plan and remove only the resources created for this environment.

## Security and scope

Use least-privilege Azure identities and managed secrets. Do not commit credentials, private keys, sensitive state, or environment-specific secret values. Treat this repository as a technical portfolio project; no customer or production outcome is claimed.
=======
Review provider settings, variable values, network access, identity assignments, and the complete plan before applying. Use a disposable environment. Resource creation can incur charges.

## Apply and clean up

Only apply after confirming the target subscription and plan. When finished, inspect the destroy plan and remove only the resources created for this project.

## State and secrets

Terraform state can contain sensitive values. Keep state in a restricted backend with encryption and access control. Never commit credentials, keys, or sensitive variable values.
>>>>>>> a520ffefb0098bbd1c7dec5811b28c31036808e5
