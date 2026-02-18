# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "keyvault" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=keyvault/v1.1.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.1.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.50.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.50.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_key_vault.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/key_vault) | resource |
| [azurerm_private_endpoint.keyvault_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_role_assignment.kv_admin](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_env"></a> [env](#input\_env) | Environment name, e.g. dev, prod. Used for naming. | `string` | n/a | yes |
| <a name="input_key_vault_name"></a> [key\_vault\_name](#input\_key\_vault\_name) | Key Vault name (globally unique) | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure location, e.g. westeurope | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group that will host the Key Vault | `string` | n/a | yes |
| <a name="input_dns"></a> [dns](#input\_dns) | Private endpoint DNS registration configuration | <pre>object({<br/>    register_pe_to_dns = optional(bool, false)<br/>    dns_id             = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_network_acls"></a> [network\_acls](#input\_network\_acls) | Key Vault firewall rules configuration | <pre>object({<br/>    default_action             = string<br/>    bypass                     = string<br/>    ip_rules                   = optional(list(string), [])<br/>    virtual_network_subnet_ids = optional(list(string), [])<br/>  })</pre> | `null` | no |
| <a name="input_networking"></a> [networking](#input\_networking) | Private endpoint networking configuration | <pre>object({<br/>    subnet_id                    = string<br/>    static_ip_address_allocation = optional(bool, false)<br/>    pe_ip                        = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Enable public network access for the Key Vault | `bool` | `false` | no |
| <a name="input_purge_protection_enabled"></a> [purge\_protection\_enabled](#input\_purge\_protection\_enabled) | Enable purge protection for the Key Vault | `bool` | `true` | no |
| <a name="input_rbac_authorization_enabled"></a> [rbac\_authorization\_enabled](#input\_rbac\_authorization\_enabled) | Enable RBAC authorization for the Key Vault | `bool` | `false` | no |
| <a name="input_sku_name"></a> [sku\_name](#input\_sku\_name) | Key Vault SKU name | `string` | `"standard"` | no |
| <a name="input_soft_delete_retention_days"></a> [soft\_delete\_retention\_days](#input\_soft\_delete\_retention\_days) | Number of retention days for soft-deleted vaults | `number` | `90` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to Key Vault resources | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_id"></a> [id](#output\_id) | Key Vault resource ID |
| <a name="output_name"></a> [name](#output\_name) | Key Vault name |
| <a name="output_private_endpoint_id"></a> [private\_endpoint\_id](#output\_private\_endpoint\_id) | Private endpoint ID (if enabled) |
| <a name="output_private_endpoint_ip"></a> [private\_endpoint\_ip](#output\_private\_endpoint\_ip) | Private endpoint IP address (if enabled and statically configured) |
| <a name="output_vault_uri"></a> [vault\_uri](#output\_vault\_uri) | Key Vault URI |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2026-02-18)

- :twisted_rightwards_arrows:**[PR #14](https://github.com/green-0-rabbit/azure-module/pull/14)** - feat: Add network ACLs configuration for Key Vault and enable public network access

## `v1.0.1` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #12](https://github.com/green-0-rabbit/azure-module/pull/12)** - fix: Update resource group name references to use variable instead of data source

## `v1.0.0` (2026-02-12)

- :twisted_rightwards_arrows:**[PR #3](https://github.com/green-0-rabbit/azure-module/pull/3)** - feat: Implement Azure Key Vault module with private endpoint support …
- feat: Implement Azure Key Vault module with private endpoint support and configuration