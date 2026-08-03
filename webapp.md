# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "webapp" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=webapp/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.1.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | ~> 4.50 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | ~> 4.50 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_linux_web_app.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/linux_web_app) | resource |
| [azurerm_monitor_diagnostic_setting.webapp_to_law](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_diagnostic_setting) | resource |
| [azurerm_private_endpoint.webapp_pe](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_endpoint) | resource |
| [azurerm_role_assignment.acr_pull_uai](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.kv_pull_uai](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_user_assigned_identity.webapp_identity](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/user_assigned_identity) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_app_config"></a> [app\_config](#input\_app\_config) | Core configuration for the web app. The resource is named "<name>-<env>", which must be<br/>globally unique across Azure. virtual\_network\_subnet\_id enables regional VNet integration for<br/>outbound traffic and must be delegated to Microsoft.Web/serverFarms. | <pre>object({<br/>    name                          = string<br/>    service_plan_id               = string<br/>    https_only                    = optional(bool, true)<br/>    enabled                       = optional(bool, true)<br/>    public_network_access_enabled = optional(bool, false)<br/>    virtual_network_subnet_id     = optional(string)<br/><br/>    # Pull container images over the virtual network. Must be true when the plan sits inside an<br/>    # App Service Environment, which rejects it being disabled, and when the registry is only<br/>    # reachable privately. The provider sends false when this is unset.<br/>    vnet_image_pull_enabled = optional(bool, false)<br/>  })</pre> | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | n/a | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for the web app. Must match the region of the service plan. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | n/a | `string` | n/a | yes |
| <a name="input_acr_config"></a> [acr\_config](#input\_acr\_config) | Configuration for the Azure Container Registry the app pulls images from, including whether to create the AcrPull role assignment. | <pre>object({<br/>    registry_fqdn          = string<br/>    acr_id                 = optional(string)<br/>    create_role_assignment = optional(bool, true)<br/>    use_managed_identity   = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_app_settings"></a> [app\_settings](#input\_app\_settings) | Application settings exposed to the app as environment variables. | `map(string)` | `{}` | no |
| <a name="input_diagnostic_setting"></a> [diagnostic\_setting](#input\_diagnostic\_setting) | Send the app's logs and metrics to a Log Analytics workspace. Leave null to create no<br/>diagnostic setting.<br/><br/>log\_categories defaults to the categories a Linux container app produces. The audit categories<br/>that only apply to Windows or to file-level auditing are left out. Azure rejects a category the<br/>resource does not support, so confirm with<br/>`az monitor diagnostic-settings categories list --resource <app id>` before adding to the list. | <pre>object({<br/>    log_analytics_workspace_id = string<br/>    log_categories = optional(list(string), [<br/>      "AppServiceHTTPLogs",<br/>      "AppServiceConsoleLogs",<br/>      "AppServiceAppLogs",<br/>      "AppServicePlatformLogs",<br/>      "AppServiceAuditLogs",<br/>      "AppServiceIPSecAuditLogs",<br/>    ])<br/>    enable_all_metrics = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_dns"></a> [dns](#input\_dns) | Private endpoint DNS registration configuration | <pre>object({<br/>    register_pe_to_dns = optional(bool, false)<br/>    dns_id             = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_key_vault_secrets"></a> [key\_vault\_secrets](#input\_key\_vault\_secrets) | App settings whose values are fetched from Key Vault at runtime, keyed by app setting name<br/>with the Key Vault secret id as the value. Secrets are always read from the vault in kv\_config,<br/>which is required when this is set and is checked against each id.<br/><br/>The module wraps each id in @Microsoft.KeyVault(SecretUri=...), which App Service resolves<br/>through the identity in key\_vault\_reference\_identity\_id -- the identity this module creates.<br/>kv\_config also grants that identity "Key Vault Secrets User" on the vault.<br/><br/>Leave the version off the id (.../secrets/name rather than .../secrets/name/version) so<br/>rotations are picked up. App Service caches resolved references, so a rotation takes effect<br/>within 24 hours, or immediately on the next app configuration change.<br/><br/>A key here overrides the same key in app\_settings. | `map(string)` | `{}` | no |
| <a name="input_kv_config"></a> [kv\_config](#input\_kv\_config) | Configuration for Key Vault integration, including Key Vault Resource ID and whether to create the Key Vault Secrets User role assignment. | <pre>object({<br/>    kv_id                  = string<br/>    create_role_assignment = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_networking"></a> [networking](#input\_networking) | Private endpoint networking configuration | <pre>object({<br/>    subnet_id                    = string<br/>    static_ip_address_allocation = optional(bool, false)<br/>    pe_ip                        = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_site_config"></a> [site\_config](#input\_site\_config) | Site configuration for the app. application\_stack.docker\_image\_name names the container image to run. | <pre>object({<br/>    always_on                         = optional(bool, true)<br/>    app_command_line                  = optional(string)<br/>    default_documents                 = optional(list(string))<br/>    health_check_path                 = optional(string)<br/>    health_check_eviction_time_in_min = optional(number)<br/>    http2_enabled                     = optional(bool, true)<br/>    load_balancing_mode               = optional(string)<br/>    minimum_tls_version               = optional(string, "1.2")<br/>    use_32_bit_worker                 = optional(bool, false)<br/>    vnet_route_all_enabled            = optional(bool)<br/>    websockets_enabled                = optional(bool, false)<br/>    worker_count                      = optional(number)<br/>    ip_restriction_default_action     = optional(string, "Allow")<br/><br/>    # This module deploys containers only. docker_registry_url defaults to the registry in<br/>    # acr_config, so it only needs setting when pulling from somewhere other than that registry.<br/>    application_stack = optional(object({<br/>      docker_image_name        = string<br/>      docker_registry_url      = optional(string)<br/>      docker_registry_username = optional(string)<br/>      docker_registry_password = optional(string)<br/>    }))<br/><br/>    cors = optional(object({<br/>      allowed_origins     = list(string)<br/>      support_credentials = optional(bool, false)<br/>    }))<br/><br/>    ip_restrictions = optional(list(object({<br/>      name                      = optional(string)<br/>      action                    = optional(string, "Allow")<br/>      priority                  = optional(number)<br/>      description               = optional(string)<br/>      ip_address                = optional(string)<br/>      service_tag               = optional(string)<br/>      virtual_network_subnet_id = optional(string)<br/>    })), [])<br/>  })</pre> | `{}` | no |
| <a name="input_sticky_settings"></a> [sticky\_settings](#input\_sticky\_settings) | App setting names that stay with a slot rather than swapping with it. | <pre>object({<br/>    app_setting_names = optional(list(string))<br/>  })</pre> | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | n/a | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_default_hostname"></a> [default\_hostname](#output\_default\_hostname) | Default hostname assigned by Azure |
| <a name="output_diagnostic_setting_id"></a> [diagnostic\_setting\_id](#output\_diagnostic\_setting\_id) | Diagnostic setting ID (if enabled) |
| <a name="output_id"></a> [id](#output\_id) | Web app resource ID |
| <a name="output_identity_client_id"></a> [identity\_client\_id](#output\_identity\_client\_id) | The client ID of the module-managed User Assigned Identity. |
| <a name="output_identity_id"></a> [identity\_id](#output\_identity\_id) | The resource ID of the module-managed User Assigned Identity. |
| <a name="output_identity_name"></a> [identity\_name](#output\_identity\_name) | The name of the module-managed User Assigned Identity. |
| <a name="output_name"></a> [name](#output\_name) | Web app name |
| <a name="output_outbound_ip_addresses"></a> [outbound\_ip\_addresses](#output\_outbound\_ip\_addresses) | Outbound IP addresses used by the app |
| <a name="output_possible_outbound_ip_addresses"></a> [possible\_outbound\_ip\_addresses](#output\_possible\_outbound\_ip\_addresses) | Every outbound IP the app could use, including those not currently in use |
| <a name="output_principal_id"></a> [principal\_id](#output\_principal\_id) | The Principal ID of the module-managed User Assigned Identity. |
| <a name="output_private_endpoint_id"></a> [private\_endpoint\_id](#output\_private\_endpoint\_id) | Private endpoint ID (if enabled) |
| <a name="output_private_endpoint_ip"></a> [private\_endpoint\_ip](#output\_private\_endpoint\_ip) | Private endpoint IP address (if enabled and statically configured) |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #24](https://github.com/green-0-rabbit/azure-module/pull/24)** - feat: add App Service modules (plan, environment, web app) with a validated example
- feat(appserviceenv,webapp): add App Service Environment and Linux Web App modules<br><br>appserviceenv wraps azurerm_app_service_environment_v3. It has no<br>location input because the environment takes its region from the subnet.<br>internal_load_balancing_mode defaults to "Web, Publishing" so the<br>environment is private by default, and dns_suffix is exposed because an<br>internal environment needs a private DNS zone of that name.<br><br>webapp wraps azurerm_linux_web_app, following the aca module: a user<br>assigned identity created in the module, acr_config and kv_config driving<br>optional AcrPull and Key Vault Secrets User role assignments, and the app<br>depending on the ACR assignment so the first image pull can authenticate.<br>Private endpoint support reuses the network_pe.tf shape shared by the<br>other modules, on the "sites" subresource.<br><br>vnet_route_all_enabled defaults to whether a VNet integration subnet was<br>supplied, so outbound traffic follows the integration subnet without the<br>caller having to set two inputs consistently.<br><br>ruby_version is omitted from application_stack: it exists in azurerm 4.x<br>but was removed in 5.x, and including it makes the module fail to<br>validate on 5.x.<br><br>Verified against azurerm 4.50.0, 4.81.0 and 5.0.1.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- chore(appservice): constrain azurerm with ~> instead of an open >=<br><br>">= 4.50.0" is unbounded, so a fresh init resolves azurerm 5.0.1 while<br>the examples are capped at ~> 4.68 and run 4.81. Modules were being<br>validated against a different major than the one they are consumed at.<br><br>"~> 4.50" keeps resolution inside 4.x, which is what the examples use,<br>while still allowing minor upgrades. Note the trailing-zero form<br>("~> 4.50.0") pins to a single minor and is what broke the examples in<br>0d3f0ba, so it is deliberately not used here.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- fix(webapp): align with aca conventions and make count plan-safe<br><br>The AcrPull role assignment sized its count from acr_config.acr_id being<br>non-null. Callers pass module.acr.id, which is unknown until the registry<br>exists, so a clean plan failed with "Invalid count argument". Gate the<br>count on the statically known flags instead and enforce that acr_id is<br>supplied through a validation on acr_config.<br><br>Follow the aca module more closely: bundle the core inputs into<br>app_config, name the app from local.resource_name so the app, its<br>identity and its private endpoint share one stem, and expose the identity<br>as principal_id / identity_name / identity_client_id.<br><br>Narrow the app surface to what this repo deploys: containers only, so the<br>language runtimes are gone from application_stack and docker_registry_url<br>defaults to the registry in acr_config. Connection strings are removed.<br>FTP is disabled at both switches, explicitly rather than by omission,<br>because the Azure default permits it.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- fix(webapp): correct two provider constraints found by a real apply<br><br>Deploying examples/webapp-simple against Azure surfaced two failures that<br>terraform validate and plan both pass.<br><br>health_check_path cannot be set on its own: azurerm requires<br>health_check_eviction_time_in_min alongside it. Derive the eviction time<br>whenever a path is set, defaulting to 2, and suppress it when there is no<br>path, so callers cannot trip the pairing. Validate the 2 to 10 range.<br><br>vnet_image_pull_enabled is optional but not computed, so leaving it out<br>makes the provider send false, which an App Service Environment rejects<br>with "cannot be disabled for app running in an app service environment".<br>Expose it on app_config so callers on an environment, or pulling from a<br>registry that is only privately reachable, can turn it on.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- feat(webapp): resolve app settings from Key Vault by reference<br><br>The aca module lets a secret carry a key_vault_secret_id so the value is<br>fetched at runtime rather than written into state. App Service has no<br>secret block; the equivalent is an app setting shaped like<br>@Microsoft.KeyVault(SecretUri=...), which the platform resolves through<br>key_vault_reference_identity_id.<br><br>Add key_vault_secrets, a map of app setting name to Key Vault secret URI.<br>The module builds the reference wrapper so callers pass a plain URI, and<br>merges the result over app_settings. key_vault_reference_identity_id<br>already points at the identity this module creates, and kv_config already<br>grants it Key Vault Secrets User, so nothing else has to be wired up.<br><br>Validation rejects anything that is not a secret URI, which would<br>otherwise reach the app as a literal setting value and fail at runtime<br>rather than at plan time.<br><br>Callers are pointed at versionless URIs so rotations are picked up<br>without a redeploy.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- refactor(webapp): tie key vault references to the vault in kv_config<br><br>Secrets always come from the vault already configured in kv_config, so<br>make that explicit rather than letting a secret id name any vault.<br><br>Two preconditions enforce it: kv_config is required when<br>key_vault_secrets is set, and every secret id must belong to that vault.<br>The second is anchored on the dot after the vault name, so a vault called<br>my-vault-prod does not satisfy a kv_config pointing at my-vault.<br><br>Without these, a secret id for another vault plans and applies happily,<br>then fails at runtime: App Service substitutes the literal<br>@Microsoft.KeyVault(...) string when it cannot resolve a reference, so<br>the app receives the wrapper text as the setting value instead of the<br>secret.<br><br>Also correct the rotation note. Omitting the version does pick up new<br>versions, but App Service caches resolved references, so it takes effect<br>within 24 hours rather than immediately.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- feat(webapp): send app logs and metrics to Log Analytics<br><br>Mirrors the diagnostic setting acaenv already creates, adapted to the<br>categories a Linux web app emits.<br><br>diagnostic_setting is null by default, so nothing is created unless a<br>workspace is supplied. log_categories defaults to the six a Linux<br>container app actually produces; the Windows-only and file-audit<br>categories are left out because Azure rejects a category the resource<br>does not support. The defaults were taken from<br>`az monitor diagnostic-settings categories list` against the deployed<br>app rather than from documentation.<br><br>A validation rejects a setting that enables neither logs nor metrics,<br>which Azure refuses.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>