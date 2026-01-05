# Single Resource Naming Example

This example demonstrates how to use the Azure Naming module to generate a standardized name for a single virtual machine resource.

## Overview

This is the simplest use case for the naming module - generating a single resource name with a defined structure. The example shows how to configure the module with minimal inputs to create a consistent Azure VM name.

## Usage

```hcl
module "naming" {
  source = "../../"

  org_abbreviation = local.org_abbreviation
  structure        = local.structure

  location  = local.location
  archetype = local.archetype

  resource_type       = "virtual_machine"
  resource_name       = "DC01"
  resource_group_name = "identity"

  case_option = "lower"
}
```

## Configuration

The example uses local variables to define the core naming components:

```hcl
locals {
  org_abbreviation = "org1"
  structure        = "TYPE-ORG-REGION-ARCH-NAME"
  location         = "uksouth"
  archetype        = "prod"
}
```

## Expected Output

With the above configuration, the module will generate:

- **Resource Name**: `vm-org1-uks-prod-dc01`
- **Global Name**: `vmorg1uksproddc01` (for globally unique resources)
- **Resource Group Name**: `rg-org1-uks-prod-identity` (based on resource_group_name value)

## Running the Example

1. Navigate to this directory:
   ```bash
   cd examples/single_resource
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

## Key Points

- **Simplicity**: Demonstrates the minimum required inputs for basic resource naming
- **Reusable Locals**: Shows how to centralize common values like organization and location
- **Case Control**: Uses `case_option = "lower"` to ensure lowercase output
- **Single Resource Pattern**: Ideal for when you need to name one specific resource

## Outputs

The example exports the following outputs:

- `vm_name` - The generated virtual machine name
- `vm_global_name` - The globally unique name variant
- `resource_group_name` - The generated resource group name

## Next Steps

For more complex scenarios involving multiple resources, see the [multiple_resources](../multiple_resources/) example.
