# terraform-azurerm-naming

This Terraform module provides a simple, flexible solution for generating consistent Azure resource names based on user-defined naming structures. It ensures uniform naming conventions whether deploying a single resource or multiple resources using `for_each` loops, making it ideal for organizations requiring standardized naming across their Azure infrastructure.

## Features

- **Flexible Naming Structure**: Define custom naming patterns using placeholders (ORG, REGION, ENV, PURPOSE, ARCH, TYPE, NAME)
- **Single or Multiple Resources**: Seamlessly works with individual resources or `for_each` loops for bulk naming operations
- **238+ Azure Resource Types**: Pre-configured abbreviations aligned with [Microsoft Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations)
- **All Azure Regions Supported**: Built-in abbreviations for every Azure region
- **Global Resource Support**: Automatically handles globally unique resources (e.g., Storage Accounts) by removing hyphens and truncating to 24 characters
- **Case Control**: Options for uppercase, lowercase, or preserve original case
- **Optional Components**: All structure placeholders are optional - use only what you need

## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 0.13 |

## Providers

No external providers required - this module uses only native Terraform functions.

## Resources

This module does not create any Azure resources - it only generates standardized names as outputs.

## Examples

Complete working examples are available in the `examples/` directory:

- **[single_resource](examples/single_resource/)** - Demonstrates basic single resource naming with common configuration
- **[multiple_resources](examples/multiple_resources/)** - Shows how to use `for_each` to name multiple resources with consistent patterns

## Naming Structure Placeholders

Use the following placeholders in your `structure` variable to build custom naming conventions:

| Placeholder | Description | Source Variable | Example Values |
|-------------|-------------|-----------------|----------------|
| **TYPE** | Resource type abbreviation (auto-mapped) | `resource_type` | `vm`, `vnet`, `st`, `kv` |
| **ORG** | Organization abbreviation | `org_abbreviation` | `contoso`, `acme`, `fabrikam` |
| **REGION** | Azure region abbreviation (auto-mapped) | `location` | `uks`, `eus`, `we` |
| **ENV** | Environment identifier | `env_abbreviation` | `prod`, `dev`, `test`, `uat` |
| **PURPOSE** | Resource purpose or function | `purpose` | `network`, `backup`, `logs` |
| **ARCH** | Workload archetype | `archetype` | `web`, `data`, `sec`, `net` |
| **NAME** | Specific resource identifier | `resource_name` | `app01`, `dc01`, `core` |

### Example Structure Patterns

```hcl
# Simple structure
structure = "TYPE-ORG-NAME"
# Result: vm-contoso-app01

# Environment-focused
structure = "TYPE-ENV-PURPOSE-NAME"
# Result: vnet-prod-dmz-frontend

# Full structure with all placeholders
structure = "TYPE-ORG-REGION-ENV-ARCH-PURPOSE-NAME"
# Result: kv-contoso-uks-prod-sec-backup-vault01

# Custom separators
structure = "ORG_ENV_TYPE_NAME"
# Result: contoso_prod_vm_app01
```

## Supported Resource Types

The module includes 238+ Azure resource types organized by service category. See [locals.types.tf](locals.types.tf) for the complete list.

### Common Resource Types

| Category | Resource Types |
|----------|----------------|
| **Compute** | `virtual_machine`, `virtual_machine_scale_set`, `availability_set`, `disk_encryption_set`, `snapshot` |
| **Networking** | `virtual_network`, `virtual_network_subnet`, `network_security_group`, `public_ip`, `load_balancer_internal`, `application_gateway`, `vpn_gateway` |
| **Storage** | `storage_account`, `file_share`, `backup_vault` |
| **Security** | `key_vault`, `bastion`, `managed_identity`, `ssh_key` |
| **Databases** | `sql_server`, `sql_database`, `cosmos_db`, `redis_cache`, `mysql_database`, `postgresql_database`, `sql_managed_instance` |
| **Containers** | `aks_cluster`, `container_registry`, `container_app`, `container_instance` |
| **Integration** | `logic_app`, `api_management`, `service_bus_namespace`, `event_hub` |
| **AI/ML** | `machine_learning_workspace`, `openai_service`, `ai_search`, `cognitive_services` |
| **Analytics** | `data_factory`, `synapse_workspace`, `databricks_workspace`, `data_explorer_cluster` |

All abbreviations are aligned with the [Microsoft Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations).

## Azure Region Abbreviations

The module automatically converts Azure region names to standardized abbreviations. Sample regions:

| Region | Abbreviation | Region | Abbreviation |
|--------|--------------|--------|--------------|
| uksouth | uks | ukwest | ukw |
| eastus | eus | eastus2 | eus2 |
| westeurope | we | northeurope | ne |
| southeastasia | sea | eastasia | ea |
| australiaeast | ae | centralus | cus |

See [locals.region.tf](locals.region.tf) for the complete list of all Azure regions.

## Inputs

### Required Inputs

The following input variables are required:

#### <a name="input_structure"></a> [structure](#input\_structure)

Description: Naming structure pattern using placeholders: ORG, REGION, ENV, PURPOSE, ARCH, TYPE, NAME. Example: 'TYPE-ORG-REGION-ENV-ARCH-NAME' produces 'vm-contoso-uks-prod-web-app01'.

Type: `string`

#### <a name="input_org_abbreviation"></a> [org\_abbreviation](#input\_org\_abbreviation)

Description: Organization or company abbreviation used in the ORG placeholder (e.g., 'contoso', 'acme', 'fabrikam'). Helps identify resources belonging to your organization.

Type: `string`

#### <a name="input_archetype"></a> [archetype](#input\_archetype)

Description: Workload archetype or classification used in the ARCH placeholder (e.g., 'web', 'data', 'sec' for security, 'net' for networking, 'id' for identity). Defines the application or infrastructure pattern.

Type: `string`

#### <a name="input_location"></a> [location](#input\_location)

Description: Azure region where the resource will be deployed (e.g., 'uksouth', 'eastus', 'westeurope'). This will be automatically converted to a region abbreviation for the REGION placeholder.

Type: `string`

### Optional Inputs

The following input variables are optional (have default values):

#### <a name="input_resource_type"></a> [resource\_type](#input\_resource\_type)

Description: Azure resource type to be named. Must match a key from the naming_convention map in locals.types.tf (e.g., 'virtual_machine', 'storage_account', 'key_vault').

Type: `string`

Default: `""`

#### <a name="input_resource_name"></a> [resource\_name](#input\_resource\_name)

Description: Base name for the resource without any naming convention applied. This value will be used in the NAME placeholder of the structure pattern (e.g., 'dc01', 'web01', 'core').

Type: `string`

Default: `""`

#### <a name="input_resource_group_structure"></a> [resource\_group\_structure](#input\_resource\_group\_structure)

Description: Optional separate naming structure for resource groups. Uses same placeholders as 'structure'. If null, the main 'structure' pattern is used. Useful when resource groups need different naming than their resources.

Type: `string`

Default: `null`

#### <a name="input_env_abbreviation"></a> [env\_abbreviation](#input\_env\_abbreviation)

Description: Environment identifier used in the ENV placeholder (e.g., 'prod', 'dev', 'test', 'uat', 'nonprod'). Optional, leave empty if not using ENV in your structure.

Type: `string`

Default: `""`

#### <a name="input_purpose"></a> [purpose](#input\_purpose)

Description: Functional purpose or workload of the resource, used in the PURPOSE placeholder (e.g., 'network', 'backup', 'monitoring'). Optional, leave empty if not using PURPOSE in your structure.

Type: `string`

Default: `""`

#### <a name="input_resource_group_purpose"></a> [resource\_group\_purpose](#input\_resource\_group\_purpose)

Description: Functional purpose of the resource group, used in the PURPOSE placeholder when resource_group_structure is defined (e.g., 'network', 'shared', 'core'). Optional.

Type: `string`

Default: `""`

#### <a name="input_deploy_abbreviation"></a> [deploy\_abbreviation](#input\_deploy\_abbreviation)

Description: Deployment-specific suffix appended to the end of the resource name (e.g., '001', 'blue', 'green'). Useful for blue-green deployments or numbered instances. Optional.

Type: `string`

Default: `""`

#### <a name="input_deployment_random_string"></a> [deployment\_random\_string](#input\_deployment\_random\_string)

Description: Random string to append for uniqueness in deployments (e.g., '7f3a', 'x9k2'). Useful for ensuring globally unique names or identifying specific deployment instances. Optional.

Type: `string`

Default: `null`

#### <a name="input_resource_name_overwrite"></a> [resource\_name\_overwrite](#input\_resource\_name\_overwrite)

Description: Bypass naming convention and use resource_name exactly as provided without applying any structure pattern. Useful for legacy systems or externally mandated names.

Type: `bool`

Default: `false`

#### <a name="input_case_option"></a> [case\_option](#input\_case\_option)

Description: Controls the case transformation of generated names. Options: 'lower' (lowercase), 'upper' (uppercase), 'none' (no transformation).

Type: `string`

Default: `"lower"`

#### <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name)

Description: [DEPRECATED] Direct resource group name override. This variable is maintained for backward compatibility but is not actively used. Use resource_group_structure for custom resource group naming.

Type: `string`

Default: `""`

## Outputs

The following outputs are exported:

### <a name="output_name"></a> [name](#output\_name)

Description: Generated resource name following the naming convention with case transformation applied.

### <a name="output_global_name"></a> [global\_name](#output\_global\_name)

Description: Generated name for globally unique resources (lowercase, no hyphens, max 24 characters). Use this output for resources like Storage Accounts, Key Vaults, Azure Cosmos DB accounts.

### <a name="output_resource_group_name"></a> [resource\_group\_name](#output\_resource\_group\_name)

Description: Generated resource group name using either the resource_group_structure or main structure pattern with case transformation applied.

## Best Practices

1. **Define Standard Structures**: Establish 2-3 standard structures for your organization (e.g., one for production, one for development)
2. **Document Your Conventions**: Maintain a guide defining what each placeholder value means in your organization
3. **Use Archetypes Consistently**: Define standard archetypes (web, data, sec, net, etc.) and use them uniformly across your infrastructure
4. **Leverage for_each**: When naming multiple related resources, use `for_each` to maintain consistency and reduce code duplication
5. **Test Global Names**: For resources like Storage Accounts, always verify the `global_name` output meets Azure's naming requirements
6. **Consider Length Limits**: Some Azure resources have strict name length limits (e.g., Storage Accounts max 24 chars, Key Vaults max 24 chars)
7. **Use Random Suffixes Wisely**: Apply `deployment_random_string` to resources that require guaranteed uniqueness across Azure

## Global vs Regular Names

Some Azure resources require globally unique names or have specific naming constraints. The module provides both output formats:

- **`name`**: Standard formatted name with your defined separators (e.g., `st-contoso-uks-prod-logs`)
- **`global_name`**: Lowercase, no hyphens, max 24 characters (e.g., `stcontosouksprodlogs`)

### Resources Requiring Global Names

Always use the `global_name` output for:

- **Storage Accounts** - Globally unique, 3-24 chars, lowercase, alphanumeric only
- **Key Vaults** - Globally unique within Azure AD tenant, 3-24 chars
- **Azure Cosmos DB accounts** - Globally unique, 3-44 chars, lowercase, alphanumeric and hyphens
- **Azure Cache for Redis** - Globally unique, 1-63 chars
- **App Configuration stores** - Globally unique, 5-50 chars

Example:

```hcl
resource "azurerm_storage_account" "example" {
  name                = module.naming["storage"].global_name  # Use global_name
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  # ...
}

resource "azurerm_virtual_network" "example" {
  name                = module.naming["vnet"].name  # Use regular name
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  # ...
}
```

## Contributing

Contributions are welcome! If you'd like to add resource types or region abbreviations:

1. **Resource Types**: Update `locals.types.tf` following Microsoft Cloud Adoption Framework naming conventions
2. **Regions**: Update `locals.region.tf` with new Azure region abbreviations
3. **Testing**: Ensure changes don't break existing functionality by running examples

## License

See [LICENSE](LICENSE) file for details.

## References

- [Azure Resource Abbreviations - Microsoft Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations)
- [Azure Resource Naming Conventions](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
- [Azure Naming Rules and Restrictions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules)
- [Terraform Module Registry Standards](https://www.terraform.io/registry/modules/publish)

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->
