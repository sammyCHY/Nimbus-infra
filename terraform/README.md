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

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Review provider settings, variable values, network access, identity assignments, and the complete plan before applying. Use a disposable environment. Resource creation can incur charges.

## Apply and clean up

Only apply after confirming the target subscription and plan. When finished, inspect the destroy plan and remove only the resources created for this project.

## State and secrets

Terraform state can contain sensitive values. Keep state in a restricted backend with encryption and access control. Never commit credentials, keys, or sensitive variable values.
