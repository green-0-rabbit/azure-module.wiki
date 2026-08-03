# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "acaenv" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=acaenv/v1.5.0"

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
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.68.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azapi"></a> [azapi](#provider\_azapi) | ~> 2.7.0 |
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.68.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azapi_resource.http_route_config](https://registry.terraform.io/providers/azure/azapi/latest/docs/resources/resource) | resource |
| [azurerm_container_app_environment.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/container_app_environment) | resource |
| [azurerm_container_app_environment_certificate.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/container_app_environment_certificate) | resource |
| [azurerm_monitor_diagnostic_setting.cae_to_law](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_diagnostic_setting) | resource |
| [azurerm_private_endpoint.acaenv_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_role_assignment.kv_secret_operator](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_env"></a> [env](#input\_env) | n/a | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for the environment (must be Switzerland North/West). | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Name of the Container App Environment | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | n/a | `string` | n/a | yes |
| <a name="input_workload_profile"></a> [workload\_profile](#input\_workload\_profile) | n/a | <pre>object({<br/>    name                  = string<br/>    workload_profile_type = string<br/>    minimum_count         = optional(number)<br/>    maximum_count         = optional(number)<br/>  })</pre> | n/a | yes |
| <a name="input_certificate_config"></a> [certificate\_config](#input\_certificate\_config) | Configuration for the Container App Environment Certificate. Supply the certificate either<br/>inline (certificate\_blob\_base64) or from Key Vault (key\_vault\_secret\_id), never both.<br/>The Key Vault path reads the secret through the environment's system-assigned identity,<br/>which needs "Key Vault Secrets User" on the vault. Pass kv\_config to have this module<br/>create that role assignment. | <pre>object({<br/>    name                    = string<br/>    certificate_blob_base64 = optional(string)<br/>    certificate_password    = optional(string, "")<br/>    key_vault_secret_id     = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_dns"></a> [dns](#input\_dns) | Private endpoint DNS registration configuration | <pre>object({<br/>    register_pe_to_dns = optional(bool, false)<br/>    dns_id             = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_http_route_configs"></a> [http\_route\_configs](#input\_http\_route\_configs) | Optional environment-level HTTP route configurations keyed by Azure child resource name. Route config names must be 3-63 chars and match ^[a-z][a-z0-9]*$. | <pre>map(object({<br/>    custom_domains = optional(list(object({<br/>      name           = string<br/>      binding_type   = optional(string)<br/>      certificate_id = optional(string)<br/>    })), [])<br/>    rules = list(object({<br/>      description = optional(string)<br/>      routes = list(object({<br/>        match = object({<br/>          path                  = optional(string)<br/>          prefix                = optional(string)<br/>          path_separated_prefix = optional(string)<br/>          case_sensitive        = optional(bool)<br/>        })<br/>        action = optional(object({<br/>          prefix_rewrite = optional(string)<br/>        }))<br/>      }))<br/>      targets = list(object({<br/>        container_app = string<br/>        label         = optional(string)<br/>        revision      = optional(string)<br/>        weight        = optional(number)<br/>      }))<br/>    }))<br/>  }))</pre> | `{}` | no |
| <a name="input_infrastructure_resource_group_name"></a> [infrastructure\_resource\_group\_name](#input\_infrastructure\_resource\_group\_name) | n/a | `string` | `null` | no |
| <a name="input_infrastructure_subnet_id"></a> [infrastructure\_subnet\_id](#input\_infrastructure\_subnet\_id) | n/a | `string` | `null` | no |
| <a name="input_kv_config"></a> [kv\_config](#input\_kv\_config) | Configuration for Key Vault integration, including Key Vault Resource ID and whether to create Key Vault Secrets User role assignment for the environment identity. | <pre>object({<br/>    kv_id                  = string<br/>    create_role_assignment = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_lb_internal_only"></a> [lb\_internal\_only](#input\_lb\_internal\_only) | n/a | `bool` | `true` | no |
| <a name="input_log_analytics_workspace_id"></a> [log\_analytics\_workspace\_id](#input\_log\_analytics\_workspace\_id) | n/a | `string` | `null` | no |
| <a name="input_logs_destination"></a> [logs\_destination](#input\_logs\_destination) | Where Container Apps Env sends logs: log-analytics (direct) or azure-monitor (via diagnostic settings) or none. | `string` | `"log-analytics"` | no |
| <a name="input_networking"></a> [networking](#input\_networking) | Private endpoint networking configuration | <pre>object({<br/>    subnet_id                    = string<br/>    static_ip_address_allocation = optional(bool, false)<br/>    pe_ip                        = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Public network access for the Container Apps environment. | `bool` | `false` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | n/a | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_certificate_id"></a> [certificate\_id](#output\_certificate\_id) | n/a |
| <a name="output_default_domain"></a> [default\_domain](#output\_default\_domain) | n/a |
| <a name="output_diagnostic_setting_id"></a> [diagnostic\_setting\_id](#output\_diagnostic\_setting\_id) | n/a |
| <a name="output_http_route_config_fqdns"></a> [http\_route\_config\_fqdns](#output\_http\_route\_config\_fqdns) | Environment-level HTTP route config FQDNs keyed by route config name when returned by the Azure API. |
| <a name="output_http_route_config_ids"></a> [http\_route\_config\_ids](#output\_http\_route\_config\_ids) | Environment-level HTTP route config resource IDs keyed by route config name. |
| <a name="output_http_route_config_names"></a> [http\_route\_config\_names](#output\_http\_route\_config\_names) | Environment-level HTTP route config resource names keyed by route config name. |
| <a name="output_id"></a> [id](#output\_id) | n/a |
| <a name="output_log_analytics_workspace_id"></a> [log\_analytics\_workspace\_id](#output\_log\_analytics\_workspace\_id) | n/a |
| <a name="output_logs_destination"></a> [logs\_destination](#output\_logs\_destination) | n/a |
| <a name="output_name"></a> [name](#output\_name) | n/a |
| <a name="output_private_endpoint_id"></a> [private\_endpoint\_id](#output\_private\_endpoint\_id) | Private endpoint ID (if enabled) |
| <a name="output_private_endpoint_ip"></a> [private\_endpoint\_ip](#output\_private\_endpoint\_ip) | Private endpoint IP address (if enabled and statically configured) |
| <a name="output_static_ip_address"></a> [static\_ip\_address](#output\_static\_ip\_address) | n/a |
| <a name="output_workload_profile_name"></a> [workload\_profile\_name](#output\_workload\_profile\_name) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v1.5.0` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/green-0-rabbit/azure-module/pull/21)** - feat(acaenv): create Key Vault role assignment for the environment identity
- feat(acaenv): create Key Vault role assignment for the environment identity<br><br>The Key Vault sourced certificate path requires the environment's<br>system-assigned identity to hold "Key Vault Secrets User" on the vault.<br>That grant was previously left to the caller, so a correct-looking<br>certificate_config would still fail at apply.<br><br>Add kv_config with the same shape the aca module already uses (kv_id<br>plus create_role_assignment, defaulting to true) and create the role<br>assignment from it. The certificate depends on the assignment so the<br>identity can read the secret before the certificate is created, matching<br>how aca orders azurerm_container_app.app behind acr_pull_uai.<br><br>Passing kv_config is the opt-in: omit it, or set create_role_assignment<br>to false, to manage the grant yourself.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

## `v1.4.0` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #20](https://github.com/green-0-rabbit/azure-module/pull/20)** - feat(acaenv): support Key Vault sourced environment certificates
- feat(acaenv): support Key Vault sourced environment certificates<br><br>Add an optional key_vault_secret_id to certificate_config so the<br>environment certificate can be read from Key Vault instead of being<br>passed inline as a base64 PFX blob. The two sources are mutually<br>exclusive and a variable validation enforces exactly one of them.<br><br>The certificate_key_vault block omits identity, so Azure resolves the<br>secret through the environment's own system-assigned identity. That<br>identity must already hold "Key Vault Secrets User" on the vault;<br>creating the role assignment stays the caller's responsibility.<br><br>certificate_blob_base64 becomes optional, so existing callers using the<br>inline path are unaffected.<br><br>Raise the azurerm floor to 4.68.0: certificate_key_vault is absent from<br>azurerm_container_app_environment_certificate in 4.50.0.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

## `v1.3.0` (2026-04-15)

- :twisted_rightwards_arrows:**[PR #19](https://github.com/green-0-rabbit/azure-module/pull/19)** - feat(acaenv): Implement environment-level HTTP route configurations with custom domains and routing rules

## `v1.2.1` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #13](https://github.com/green-0-rabbit/azure-module/pull/13)** - fix: Remove unused data source for resource group and update parent_id reference in AI Foundry module

## `v1.2.0` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #11](https://github.com/green-0-rabbit/azure-module/pull/11)** - feat: Update location validation to include Northeurope for Azure region
- feat: Update location validation to include Northeurope for Azure regions

## `v1.1.0` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/green-0-rabbit/azure-module/pull/10)** - Feat/ex todo api
- feat: Add Terraform instructions, update examples, and refactor scripts

## `v1.0.0` (2026-02-12)

- :twisted_rightwards_arrows:**[PR #7](https://github.com/green-0-rabbit/azure-module/pull/7)** - feat: Implement Azure Container App Environment module with pep
- feat: Implement Azure Container App Environment module with networking and private endpoint support