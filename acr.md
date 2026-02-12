# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "acr" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=acr/v1.0.0"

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
| [azurerm_container_registry.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/container_registry) | resource |
| [azurerm_private_endpoint.acr_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_acr_name"></a> [acr\_name](#input\_acr\_name) | ACR name (globally unique, 5-50 alphanumeric) | `string` | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | Environment name, e.g. dev, prod. Used for tagging and naming. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure location, e.g. westeurope | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group that will host the ACR | `string` | n/a | yes |
| <a name="input_create_private_link_dns_zone"></a> [create\_private\_link\_dns\_zone](#input\_create\_private\_link\_dns\_zone) | Create the privatelink.azurecr.io Private DNS zone | `bool` | `true` | no |
| <a name="input_dns"></a> [dns](#input\_dns) | Private endpoint DNS registration configuration | <pre>object({<br/>    register_pe_to_dns = optional(bool, false)<br/>    dns_id             = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_dns_link_name_prefix"></a> [dns\_link\_name\_prefix](#input\_dns\_link\_name\_prefix) | Prefix used for DNS VNet link names | `string` | `"link"` | no |
| <a name="input_networking"></a> [networking](#input\_networking) | Private endpoint networking configuration | <pre>object({<br/>    subnet_id                    = string<br/>    static_ip_address_allocation = optional(bool, false)<br/>    pe_ip                        = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_public_access_enabled"></a> [public\_access\_enabled](#input\_public\_access\_enabled) | Enable public network access for the ACR | `bool` | `false` | no |
| <a name="input_sku"></a> [sku](#input\_sku) | ACR SKU (Premium required if a Private Endpoint is attached later) | `string` | `"Premium"` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Tags to apply to ACR and DNS resources | `map(string)` | `{}` | no |
| <a name="input_vnet_ids"></a> [vnet\_ids](#input\_vnet\_ids) | List of VNet IDs to link to the privatelink.azurecr.io zone | `list(string)` | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_id"></a> [id](#output\_id) | ACR resource ID |
| <a name="output_login_server"></a> [login\_server](#output\_login\_server) | ACR login server (e.g., <name>.azurecr.io) |
| <a name="output_name"></a> [name](#output\_name) | ACR name |
| <a name="output_private_endpoint_ip"></a> [private\_endpoint\_ip](#output\_private\_endpoint\_ip) | Private endpoint IP address for ACR Private Link (if enabled) |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-02-12)

- :twisted_rightwards_arrows:**[PR #1](https://github.com/green-0-rabbit/azure-module/pull/1)** - feat:Implement ACR module with private endpoint support