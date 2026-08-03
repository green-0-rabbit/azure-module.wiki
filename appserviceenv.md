# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "appserviceenv" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=appserviceenv/v1.0.0"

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
| [azurerm_app_service_environment_v3.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/app_service_environment_v3) | resource |
| [azurerm_monitor_diagnostic_setting.ase_to_law](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/monitor_diagnostic_setting) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_env"></a> [env](#input\_env) | n/a | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Name of the App Service Environment. Used verbatim as the resource name. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | n/a | `string` | n/a | yes |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | Dedicated subnet for the environment. It must be delegated to Microsoft.Web/hostingEnvironments<br/>and hold no other resources.<br/><br/>Sizing: /27 (32 addresses) is the minimum Azure accepts, /24 (256) is recommended for production,<br/>and /23 (512) if you expect to scale near the 200 instance cap with frequent scale operations.<br/>Five addresses are reserved for management and the platform uses a further 7 to 27 for<br/>supporting infrastructure, so a /27 leaves very little room for App Service plan instances.<br/>Changing the subnet after creation requires a support ticket.<br/><br/>The environment takes its region from this subnet, which is why the module has no location input. | `string` | n/a | yes |
| <a name="input_allow_new_private_endpoint_connections"></a> [allow\_new\_private\_endpoint\_connections](#input\_allow\_new\_private\_endpoint\_connections) | Allow new private endpoint connections to be created against this environment. | `bool` | `false` | no |
| <a name="input_cluster_settings"></a> [cluster\_settings](#input\_cluster\_settings) | Environment-level cluster settings, keyed by setting name (for example DisableTls1.0). | `map(string)` | `{}` | no |
| <a name="input_dedicated_host_count"></a> [dedicated\_host\_count](#input\_dedicated\_host\_count) | Number of dedicated hosts to reserve for the environment. Leave null unless you need host-level isolation. | `number` | `null` | no |
| <a name="input_diagnostic_setting"></a> [diagnostic\_setting](#input\_diagnostic\_setting) | Send the environment's platform logs and metrics to a Log Analytics workspace. Leave null to<br/>create no diagnostic setting.<br/><br/>This covers the environment itself -- scaling, upgrades, health -- and not the traffic of the<br/>apps inside it. AppServiceEnvironmentPlatformLogs is the only log category the environment<br/>exposes. Application logs (HTTP, console, app) exist only per site, so set diagnostic\_setting<br/>on the webapp module as well if you want those. This differs from acaenv, where the<br/>environment-level categories carry every app's logs. | <pre>object({<br/>    log_analytics_workspace_id = string<br/>    log_categories             = optional(list(string), ["AppServiceEnvironmentPlatformLogs"])<br/>    enable_all_metrics         = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_internal_load_balancing_mode"></a> [internal\_load\_balancing\_mode](#input\_internal\_load\_balancing\_mode) | Set to "Web, Publishing" for an internal (ILB) environment reachable only from the VNet, or "None" to expose it publicly. | `string` | `"Web, Publishing"` | no |
| <a name="input_remote_debugging_enabled"></a> [remote\_debugging\_enabled](#input\_remote\_debugging\_enabled) | Allow remote debugging against apps hosted in this environment. | `bool` | `false` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | n/a | `map(string)` | `{}` | no |
| <a name="input_zone_redundant"></a> [zone\_redundant](#input\_zone\_redundant) | Spread the environment across availability zones. Only available in regions that support zones, and cannot be changed after creation. | `bool` | `false` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_diagnostic_setting_id"></a> [diagnostic\_setting\_id](#output\_diagnostic\_setting\_id) | Diagnostic setting ID (if enabled) |
| <a name="output_dns_suffix"></a> [dns\_suffix](#output\_dns\_suffix) | DNS suffix for apps in this environment. An internal environment needs a private DNS zone of this name. |
| <a name="output_external_inbound_ip_addresses"></a> [external\_inbound\_ip\_addresses](#output\_external\_inbound\_ip\_addresses) | Inbound IP addresses of a public environment. Empty when the environment is internal. |
| <a name="output_id"></a> [id](#output\_id) | App Service Environment resource ID. Pass this to appserviceplan.app\_service\_environment\_id. |
| <a name="output_internal_inbound_ip_addresses"></a> [internal\_inbound\_ip\_addresses](#output\_internal\_inbound\_ip\_addresses) | Inbound IP addresses of an internal (ILB) environment. Empty when the environment is public. |
| <a name="output_is_internal"></a> [is\_internal](#output\_is\_internal) | Whether the environment uses an internal load balancer |
| <a name="output_linux_outbound_ip_addresses"></a> [linux\_outbound\_ip\_addresses](#output\_linux\_outbound\_ip\_addresses) | Outbound IP addresses used by Linux apps in this environment |
| <a name="output_location"></a> [location](#output\_location) | Region the environment was placed in, taken from the subnet |
| <a name="output_name"></a> [name](#output\_name) | App Service Environment name |
| <a name="output_pricing_tier"></a> [pricing\_tier](#output\_pricing\_tier) | Pricing tier reported by Azure for the environment |
| <a name="output_windows_outbound_ip_addresses"></a> [windows\_outbound\_ip\_addresses](#output\_windows\_outbound\_ip\_addresses) | Outbound IP addresses used by Windows apps in this environment |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #24](https://github.com/green-0-rabbit/azure-module/pull/24)** - feat: add App Service modules (plan, environment, web app) with a validated example
- feat(appserviceenv,webapp): add App Service Environment and Linux Web App modules<br><br>appserviceenv wraps azurerm_app_service_environment_v3. It has no<br>location input because the environment takes its region from the subnet.<br>internal_load_balancing_mode defaults to "Web, Publishing" so the<br>environment is private by default, and dns_suffix is exposed because an<br>internal environment needs a private DNS zone of that name.<br><br>webapp wraps azurerm_linux_web_app, following the aca module: a user<br>assigned identity created in the module, acr_config and kv_config driving<br>optional AcrPull and Key Vault Secrets User role assignments, and the app<br>depending on the ACR assignment so the first image pull can authenticate.<br>Private endpoint support reuses the network_pe.tf shape shared by the<br>other modules, on the "sites" subresource.<br><br>vnet_route_all_enabled defaults to whether a VNet integration subnet was<br>supplied, so outbound traffic follows the integration subnet without the<br>caller having to set two inputs consistently.<br><br>ruby_version is omitted from application_stack: it exists in azurerm 4.x<br>but was removed in 5.x, and including it makes the module fail to<br>validate on 5.x.<br><br>Verified against azurerm 4.50.0, 4.81.0 and 5.0.1.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- chore(appservice): constrain azurerm with ~> instead of an open >=<br><br>">= 4.50.0" is unbounded, so a fresh init resolves azurerm 5.0.1 while<br>the examples are capped at ~> 4.68 and run 4.81. Modules were being<br>validated against a different major than the one they are consumed at.<br><br>"~> 4.50" keeps resolution inside 4.x, which is what the examples use,<br>while still allowing minor upgrades. Note the trailing-zero form<br>("~> 4.50.0") pins to a single minor and is what broke the examples in<br>0d3f0ba, so it is deliberately not used here.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- docs(appserviceenv): correct the subnet sizing guidance<br><br>The minimum subnet for an App Service Environment v3 is /27, not /24.<br>/24 is the recommendation for production and /23 is suggested when<br>scaling near the 200 instance cap. Five addresses are reserved for<br>management and the platform uses a further 7 to 27, which is why a /27<br>leaves little room for plan instances.<br><br>Also drop the claim that the subnet cannot be changed later: moving an<br>environment to a new subnet is supported via a support ticket.<br><br>Ref: https://learn.microsoft.com/en-us/azure/app-service/environment/networking<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- feat(appserviceenv): send environment platform logs to Log Analytics<br><br>Adds the diagnostic setting at the environment level, alongside the one<br>the webapp module creates per app.<br><br>Both are needed, which is where the acaenv analogy stops holding. On a<br>Container Apps environment the environment-level categories carry every<br>app's logs, so one setting covers everything. An App Service Environment<br>exposes only AppServiceEnvironmentPlatformLogs -- scaling, upgrades,<br>health -- and application traffic is emitted per site. Neither level sees<br>what the other does.<br><br>The single category was read from<br>`az monitor diagnostic-settings categories list` against the deployed<br>environment, not assumed.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>