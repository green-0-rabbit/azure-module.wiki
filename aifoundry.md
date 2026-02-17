# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aifoundry" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=aifoundry/v1.1.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.1.0 |
| <a name="requirement_azapi"></a> [azapi](#requirement\_azapi) | ~> 2.7.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.50.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azapi"></a> [azapi](#provider\_azapi) | ~> 2.7.0 |
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.50.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azapi_resource.ai_foundry](https://registry.terraform.io/providers/azure/azapi/latest/docs/resources/resource) | resource |
| [azapi_resource_action.purge_ai_foundry](https://registry.terraform.io/providers/azure/azapi/latest/docs/resources/resource_action) | resource |
| [azurerm_cognitive_account_rai_policy.content_filter](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cognitive_account_rai_policy) | resource |
| [azurerm_cognitive_deployment.aifoundry_deployment](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cognitive_deployment) | resource |
| [azurerm_private_endpoint.ai_foundry_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azapi_resource_action.keys](https://registry.terraform.io/providers/azure/azapi/latest/docs/data-sources/resource_action) | data source |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_app_name"></a> [app\_name](#input\_app\_name) | n/a | `string` | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | Environment name, e.g. dev, prod. Used for tagging and naming. | `string` | n/a | yes |
| <a name="input_kind"></a> [kind](#input\_kind) | Specifies the type of Cognitive Service Account that should be created | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | The name of the Azure region where to provision the resources | `string` | n/a | yes |
| <a name="input_models"></a> [models](#input\_models) | List of models to deploy on AI Foundry | <pre>map(object({<br/>    version  = string<br/>    capacity = optional(number, 5)<br/>    sku      = optional(string, "GlobalStandard")<br/>    format   = optional(string, "OpenAI")<br/>  }))</pre> | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group | `string` | n/a | yes |
| <a name="input_sku_name"></a> [sku\_name](#input\_sku\_name) | Specifies the SKU Name for this Cognitive Service Account | `string` | n/a | yes |
| <a name="input_dns"></a> [dns](#input\_dns) | DNS configuration for AI Foundry | <pre>object({<br/>    register_pe_to_dns = optional(bool, false)<br/>    ai_foundry_dns_ids = optional(list(string), [])<br/>  })</pre> | `null` | no |
| <a name="input_networking"></a> [networking](#input\_networking) | n/a | <pre>object({<br/>    subnet_id                    = string<br/>    static_ip_address_allocation = optional(bool, false)<br/>    cognitive_services_pe_ip     = optional(string)<br/>    openai_pe_ip                 = optional(string)<br/>    services_pe_ip               = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Public network access for the Container Apps environment. | `bool` | `false` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | A mapping of tags to assign to the resources. will be merged with the mandatory tags | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_ai_foundry_id"></a> [ai\_foundry\_id](#output\_ai\_foundry\_id) | The resource ID of the AI Foundry account. |
| <a name="output_ai_foundry_name"></a> [ai\_foundry\_name](#output\_ai\_foundry\_name) | The name of the AI Foundry account. |
| <a name="output_cognitive_deployment_id"></a> [cognitive\_deployment\_id](#output\_cognitive\_deployment\_id) | n/a |
| <a name="output_cognitive_services_private_endpoint_ip"></a> [cognitive\_services\_private\_endpoint\_ip](#output\_cognitive\_services\_private\_endpoint\_ip) | Private endpoint IP for the Cognitive Services endpoint. |
| <a name="output_openai_endpoint"></a> [openai\_endpoint](#output\_openai\_endpoint) | OpenAI endpoint for the AI Foundry account. |
| <a name="output_openai_private_endpoint_ip"></a> [openai\_private\_endpoint\_ip](#output\_openai\_private\_endpoint\_ip) | Private endpoint IP for the OpenAI endpoint. |
| <a name="output_primary_access_key"></a> [primary\_access\_key](#output\_primary\_access\_key) | The primary access key for the AI Foundry account. |
| <a name="output_services_private_endpoint_ip"></a> [services\_private\_endpoint\_ip](#output\_services\_private\_endpoint\_ip) | Private endpoint IP for the Services endpoint. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.1` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #13](https://github.com/green-0-rabbit/azure-module/pull/13)** - fix: Remove unused data source for resource group and update parent_id reference in AI Foundry module

## `v1.1.0` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/green-0-rabbit/azure-module/pull/10)** - Feat/ex todo api
- feat: Add example deployment recipes and enhance README<br><br>- Introduced example deployment recipes in terraform.instructions.md for initializing, planning, and applying examples.<br>- Created a new README.md file detailing available modules, usage with Git tags, prerequisites, and local example execution steps.<br>- Updated .gitignore to include .env for secrets management.<br>- Modified AI Foundry configurations to use a simplified subdomain naming convention.<br>- Added setup script for managing admin password in environment variables.<br>- Implemented a new example for the todo-api, including configurations for Azure Container Apps, PostgreSQL, Key Vault, and networking.<br>- Created necessary Terraform files for the todo-api example, including variables, outputs, and resource definitions.<br>- Enhanced justfile with environment setup and example execution commands.

## `v1.0.0` (2026-02-12)

- :twisted_rightwards_arrows:**[PR #2](https://github.com/green-0-rabbit/azure-module/pull/2)** - feat: Add AI Foundry module with private endpoint and deployment conf
- feat: Add AI Foundry module with private endpoint and deployment configurations