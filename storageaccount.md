# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "storageaccount" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=storageaccount/v1.1.0"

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
| [azurerm_private_endpoint.storageaccount_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_private_endpoint.storageaccount_queue_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_storage_account.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_account) | resource |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_env"></a> [env](#input\_env) | Environment name, e.g. dev, prod. Used for naming context. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure location, e.g. westeurope | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group that will host the storage account | `string` | n/a | yes |
| <a name="input_storage_account_name"></a> [storage\_account\_name](#input\_storage\_account\_name) | Storage account name (globally unique, lowercase 3-24 chars) | `string` | n/a | yes |
| <a name="input_account_kind"></a> [account\_kind](#input\_account\_kind) | Storage account kind | `string` | `"StorageV2"` | no |
| <a name="input_account_replication_type"></a> [account\_replication\_type](#input\_account\_replication\_type) | Storage account replication type | `string` | `"LRS"` | no |
| <a name="input_account_tier"></a> [account\_tier](#input\_account\_tier) | Storage account tier | `string` | `"Standard"` | no |
| <a name="input_allow_nested_items_to_be_public"></a> [allow\_nested\_items\_to\_be\_public](#input\_allow\_nested\_items\_to\_be\_public) | Allow nested items in blobs to be publicly accessible | `bool` | `false` | no |
| <a name="input_dns"></a> [dns](#input\_dns) | Private endpoint DNS registration configuration | <pre>object({<br/>    register_pe_to_dns = optional(bool, false)<br/>    dns_id             = optional(string)<br/>    queue_dns_id       = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_min_tls_version"></a> [min\_tls\_version](#input\_min\_tls\_version) | Minimum TLS version | `string` | `"TLS1_2"` | no |
| <a name="input_networking"></a> [networking](#input\_networking) | Private endpoint networking configuration | <pre>object({<br/>    subnet_id                    = string<br/>    static_ip_address_allocation = optional(bool, false)<br/>    pe_ip                        = optional(string)<br/>    queue_pe_ip                  = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Enable public network access for the storage account | `bool` | `false` | no |
| <a name="input_shared_access_key_enabled"></a> [shared\_access\_key\_enabled](#input\_shared\_access\_key\_enabled) | Enable shared access key authorization for the storage account | `bool` | `false` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to storage account resources | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_id"></a> [id](#output\_id) | Storage account resource ID |
| <a name="output_name"></a> [name](#output\_name) | Storage account name |
| <a name="output_primary_blob_endpoint"></a> [primary\_blob\_endpoint](#output\_primary\_blob\_endpoint) | Primary blob endpoint URL |
| <a name="output_private_endpoint_id"></a> [private\_endpoint\_id](#output\_private\_endpoint\_id) | Private endpoint ID (if enabled) |
| <a name="output_private_endpoint_ip"></a> [private\_endpoint\_ip](#output\_private\_endpoint\_ip) | Private endpoint IP address (if enabled and statically configured) |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.0` (2026-03-27)

- :twisted_rightwards_arrows:**[PR #15](https://github.com/green-0-rabbit/azure-module/pull/15)** - feat: Add support for queue private endpoint configuration in storage account module

## `v1.0.1` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #12](https://github.com/green-0-rabbit/azure-module/pull/12)** - fix: Update resource group name references to use variable instead of data source

## `v1.0.0` (2026-02-12)

- :twisted_rightwards_arrows:**[PR #5](https://github.com/green-0-rabbit/azure-module/pull/5)** - feat: Add Azure Storage Account module with private endpoint support