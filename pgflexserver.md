# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "pgflexserver" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=pgflexserver/v1.0.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.1.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 3.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 3.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_postgresql_flexible_server.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/postgresql_flexible_server) | resource |
| [azurerm_postgresql_flexible_server_database.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/postgresql_flexible_server_database) | resource |
| [azurerm_private_endpoint.pgflex_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_location"></a> [location](#input\_location) | The location/region where the PostgreSQL Server should be created. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | The name of the resource group in which to create the PostgreSQL Server. | `string` | n/a | yes |
| <a name="input_server_name"></a> [server\_name](#input\_server\_name) | The name of the PostgreSQL Flexible Server. | `string` | n/a | yes |
| <a name="input_sku_name"></a> [sku\_name](#input\_sku\_name) | The SKU Name for the PostgreSQL Flexible Server. The name of the SKU, follows the tier + name pattern (e.g. B\_Standard\_B1ms, GP\_Standard\_D4s\_v3, MO\_Standard\_E4s\_v3). | `string` | n/a | yes |
| <a name="input_storage_mb"></a> [storage\_mb](#input\_storage\_mb) | The max storage allowed for the PostgreSQL Flexible Server. Possible values are 32768, 65536, 131072, 262144, 524288, 1048576, 2097152, 4193280, 4194304, 8388608, 16777216, 33554432. | `number` | n/a | yes |
| <a name="input_storage_tier"></a> [storage\_tier](#input\_storage\_tier) | The name of storage performance tier for IOPS of the PostgreSQL Flexible Server. Possible values are P4, P6, P10, P15, P20, P30, P40, P50, P60, P70, P80. | `string` | n/a | yes |
| <a name="input_administrator_login"></a> [administrator\_login](#input\_administrator\_login) | The Administrator Login for the PostgreSQL Flexible Server. | `string` | `null` | no |
| <a name="input_administrator_password"></a> [administrator\_password](#input\_administrator\_password) | The Password associated with the administrator\_login for the PostgreSQL Flexible Server. | `string` | `null` | no |
| <a name="input_authentication"></a> [authentication](#input\_authentication) | Authentication configuration for the PostgreSQL Flexible Server | <pre>object({<br/>    active_directory_auth_enabled = optional(bool)<br/>    password_auth_enabled         = optional(bool)<br/>  })</pre> | `null` | no |
| <a name="input_backup_retention_days"></a> [backup\_retention\_days](#input\_backup\_retention\_days) | The backup retention days for the PostgreSQL Flexible Server. | `number` | `7` | no |
| <a name="input_databases"></a> [databases](#input\_databases) | List of databases to create on the PostgreSQL Flexible Server | <pre>list(object({<br/>    name      = string<br/>    collation = optional(string, "en_US.utf8")<br/>    charset   = optional(string, "UTF8")<br/>  }))</pre> | `[]` | no |
| <a name="input_dns"></a> [dns](#input\_dns) | Private endpoint DNS registration configuration | <pre>object({<br/>    register_pe_to_dns = optional(bool, false)<br/>    pgflex_dns_id      = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_networking"></a> [networking](#input\_networking) | Private endpoint networking configuration | <pre>object({<br/>    subnet_id                    = string<br/>    static_ip_address_allocation = optional(bool, false)<br/>    pe_ip                        = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_postgres_version"></a> [postgres\_version](#input\_postgres\_version) | The version of PostgreSQL to use. | `string` | `"16"` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Whether or not public network access is allowed for this server. | `bool` | `false` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | A mapping of tags to assign to the resource. | `map(string)` | `{}` | no |
| <a name="input_zone"></a> [zone](#input\_zone) | The availability zone for the PostgreSQL Flexible Server. | `string` | `"1"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_administrator_login"></a> [administrator\_login](#output\_administrator\_login) | The administrator login of the PostgreSQL Flexible Server. |
| <a name="output_database_ids"></a> [database\_ids](#output\_database\_ids) | Map of created databases by name to resource ID. |
| <a name="output_database_names"></a> [database\_names](#output\_database\_names) | Names of databases created. |
| <a name="output_fqdn"></a> [fqdn](#output\_fqdn) | The FQDN of the PostgreSQL Flexible Server. |
| <a name="output_id"></a> [id](#output\_id) | The ID of the PostgreSQL Flexible Server. |
| <a name="output_private_endpoint_id"></a> [private\_endpoint\_id](#output\_private\_endpoint\_id) | Private endpoint ID (if enabled) |
| <a name="output_private_endpoint_ip"></a> [private\_endpoint\_ip](#output\_private\_endpoint\_ip) | Private endpoint IP address (if enabled and statically configured) |
| <a name="output_server_name"></a> [server\_name](#output\_server\_name) | The name of the PostgreSQL Flexible Server. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.1` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #12](https://github.com/green-0-rabbit/azure-module/pull/12)** - fix: Update resource group name references to use variable instead of data source

## `v1.0.0` (2026-02-12)

- :twisted_rightwards_arrows:**[PR #4](https://github.com/green-0-rabbit/azure-module/pull/4)** - feat: Add PostgreSQL Flexible Server module with pe
- feat: Add PostgreSQL Flexible Server module with private endpoint support