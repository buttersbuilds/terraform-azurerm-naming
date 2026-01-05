# Multiple Resources Naming Example

This example demonstrates how to use the Azure Naming module with `for_each` to generate standardized names for multiple resources simultaneously, ensuring naming consistency across your infrastructure.

## Overview

This pattern is ideal when you need to name several related resources with a consistent structure. Using `for_each` with the naming module allows you to:

- Maintain a single source of truth for naming configuration
- Generate names for multiple resource types in one module call
- Optionally add random suffixes for globally unique resources
- Reduce code duplication

## Usage

```hcl
resource "random_string" "resource_name_randoms" {
  length  = 4
  upper   = false
  lower   = true
  numeric = true
  special = false
}

module "naming" {
  source   = "../../"
  for_each = local.resource_naming

  resource_type       = each.value.resource_type
  resource_name       = each.value.resource_name
  resource_group_name = try(each.value.resource_group_name, local.resource_group_name)

  org_abbreviation = local.org_abbreviation
  structure        = local.structure
  location         = local.location
  archetype        = local.archetype

  upper_case_resource_name       = false
  upper_case_resource_group_name = false

  deployment_random_string = try(each.value.random, false) ? random_string.resource_name_randoms.result : null
}
```

## Configuration

The example defines multiple resources in a local map:

```hcl
locals {
  org_abbreviation = "org1"
  structure        = "TYPE-ORG-REGION-ARCH-NAME"
  location         = "uksouth"
  archetype        = "prod"

  resource_group_name = "test"

  resource_naming = {
    virtual_network = {
      resource_type = "virtual_network"
      resource_name = "prod-spoke"
    }
    sa_intermediate = {
      resource_type = "storage_account"
      resource_name = "rawdata"
    }
    vm_name = {
      resource_type = "virtual_machine"
      resource_name = "downloader"
    }
    vm_nic = {
      resource_type = "network_interface"
      resource_name = "downloader"
    }
    vm_disk = {
      resource_type = "managed_disk_os"
      resource_name = "downloader"
    }
    route_table = {
      resource_type = "route_table"
      resource_name = "prod-spoke"
    }
    public_ip = {
      resource_type = "public_ip"
      resource_name = "downloader"
    }
    keyvault = {
      resource_type = "key_vault"
      resource_name = "rawdata"
      random        = true  # Adds random suffix for global uniqueness
    }
  }
}
```

## Expected Outputs

With the above configuration, the module will generate names for all resources:

| Resource | Key | Generated Name | Global Name (if applicable) |
|----------|-----|----------------|----------------------------|
| Virtual Network | `virtual_network` | `vnet-org1-uks-prod-prod-spoke` | - |
| Storage Account | `sa_intermediate` | `st-org1-uks-prod-rawdata` | `storg1uksprodrawdata` |
| Virtual Machine | `vm_name` | `vm-org1-uks-prod-downloader` | - |
| Network Interface | `vm_nic` | `nic-org1-uks-prod-downloader` | - |
| OS Disk | `vm_disk` | `osdisk-org1-uks-prod-downloader` | - |
| Route Table | `route_table` | `rt-org1-uks-prod-prod-spoke` | - |
| Public IP | `public_ip` | `pip-org1-uks-prod-downloader` | - |
| Key Vault | `keyvault` | `kv-org1-uks-prod-rawdata<random>` | `kvorg1uksprodrawdata<random>` |

Note: `<random>` represents the 4-character random string added to ensure global uniqueness.

## Running the Example

1. Navigate to this directory:
   ```bash
   cd examples/multiple_resources
   ```

2. Initialize Terraform:
   ```bash
   terraform init
   ```

3. Review the plan:
   ```bash
   terraform plan
   ```

4. Apply the configuration:
   ```bash
   terraform apply
   ```

## Key Features Demonstrated

### 1. for_each Loop
Uses Terraform's `for_each` to iterate over a map of resources, creating a naming module instance for each.

### 2. Random Suffix for Global Resources
Shows how to conditionally add a random suffix to specific resources (like Key Vault) that require global uniqueness:

```hcl
deployment_random_string = try(each.value.random, false) ? random_string.resource_name_randoms.result : null
```

### 3. Shared Configuration
Common values like `org_abbreviation`, `structure`, `location`, and `archetype` are defined once and reused across all resources.

### 4. Flexible Resource Group Assignment
Demonstrates using `try()` to allow per-resource resource group overrides while defaulting to a common value.

## Using the Generated Names

After applying, you can reference the generated names in your resource definitions:

```hcl
resource "azurerm_virtual_network" "spoke" {
  name                = module.naming["virtual_network"].name
  location            = local.location
  resource_group_name = module.naming["virtual_network"].resource_group_name
  # ...
}

resource "azurerm_storage_account" "intermediate" {
  name                = module.naming["sa_intermediate"].global_name  # Use global_name for storage
  location            = local.location
  resource_group_name = module.naming["sa_intermediate"].resource_group_name
  # ...
}

resource "azurerm_key_vault" "vault" {
  name                = module.naming["keyvault"].global_name  # Use global_name for key vault
  location            = local.location
  resource_group_name = module.naming["keyvault"].resource_group_name
  # ...
}
```

## Outputs

The example exports all generated names in a map format for easy reference:

```hcl
output "resource_names" {
  value = {
    for k, v in module.naming : k => {
      name               = v.name
      global_name        = v.global_name
      resource_group_name = v.resource_group_name
    }
  }
}
```

## Best Practices Shown

1. **Centralized Configuration**: All common naming parameters are defined in locals
2. **Resource Type Mapping**: Each resource explicitly specifies its type for correct abbreviation mapping
3. **Conditional Random Strings**: Only resources requiring global uniqueness get random suffixes
4. **Consistent Structure**: All resources use the same naming structure for organizational consistency
5. **Reusable Pattern**: The map-based approach can easily be extended to additional resources

## Next Steps

- Review the [single_resource](../single_resource/) example for simpler use cases
- Adapt this pattern for your own infrastructure by modifying the `resource_naming` map
- Experiment with different `structure` patterns to match your organization's standards
