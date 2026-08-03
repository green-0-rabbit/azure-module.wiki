# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "appserviceplan" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=appserviceplan/v1.0.0"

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
| [azurerm_service_plan.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/service_plan) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_env"></a> [env](#input\_env) | n/a | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for the plan. When app\_service\_environment\_id is set, this must match the region of the App Service Environment. | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Name of the App Service Plan. Used verbatim as the resource name. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | n/a | `string` | n/a | yes |
| <a name="input_app_service_environment_id"></a> [app\_service\_environment\_id](#input\_app\_service\_environment\_id) | Resource ID of an App Service Environment v3 to place this plan inside. Leave null for a multi-tenant plan. Requires an Isolated v2 sku\_name. | `string` | `null` | no |
| <a name="input_maximum_elastic_worker_count"></a> [maximum\_elastic\_worker\_count](#input\_maximum\_elastic\_worker\_count) | Maximum number of workers for elastic scale. Only meaningful on plans that support elastic scaling. | `number` | `null` | no |
| <a name="input_os_type"></a> [os\_type](#input\_os\_type) | Operating system for the plan: Linux, Windows, or WindowsContainer. Cannot be changed after creation. | `string` | `"Linux"` | no |
| <a name="input_per_site_scaling_enabled"></a> [per\_site\_scaling\_enabled](#input\_per\_site\_scaling\_enabled) | Allow apps on this plan to scale independently of each other. | `bool` | `false` | no |
| <a name="input_sku_name"></a> [sku\_name](#input\_sku\_name) | Plan SKU. Isolated v2 (I1v2 to I6v2) is only valid inside an App Service Environment, and an<br/>App Service Environment only accepts Isolated v2. Consumption, Elastic Premium and Workflow<br/>Standard SKUs are intentionally not accepted; this module targets web apps. | `string` | `"P1v3"` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | n/a | `map(string)` | `{}` | no |
| <a name="input_worker_count"></a> [worker\_count](#input\_worker\_count) | Number of workers (instances) allocated to the plan. Leave null to let Azure apply the SKU default. | `number` | `null` | no |
| <a name="input_zone_balancing_enabled"></a> [zone\_balancing\_enabled](#input\_zone\_balancing\_enabled) | Spread workers across availability zones. Requires a region with zones and a SKU that supports zone redundancy; worker\_count must be high enough to cover the zones. | `bool` | `false` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_app_service_environment_id"></a> [app\_service\_environment\_id](#output\_app\_service\_environment\_id) | App Service Environment the plan sits inside, if any |
| <a name="output_id"></a> [id](#output\_id) | App Service Plan resource ID |
| <a name="output_kind"></a> [kind](#output\_kind) | Plan kind as reported by Azure |
| <a name="output_name"></a> [name](#output\_name) | App Service Plan name |
| <a name="output_os_type"></a> [os\_type](#output\_os\_type) | Operating system the plan was created for |
| <a name="output_sku_name"></a> [sku\_name](#output\_sku\_name) | SKU the plan runs on |
| <a name="output_worker_count"></a> [worker\_count](#output\_worker\_count) | Number of workers allocated to the plan |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #24](https://github.com/green-0-rabbit/azure-module/pull/24)** - feat: add App Service modules (plan, environment, web app) with a validated example
- feat(appserviceplan): add App Service Plan module<br><br>First of the App Service modules. Wraps azurerm_service_plan with the<br>repo's existing module layout: name/env derived resource_name, local.tags<br>merged over var.tags, and validation kept in the variable blocks.<br><br>sku_name is restricted to the Free, Shared, Basic, Standard, Premium<br>v2/v3/mv3 and Isolated v2 tiers. Consumption, Elastic Premium and<br>Workflow Standard are excluded because this module targets web apps.<br><br>app_service_environment_id is optional and defaults to null, so an App<br>Service Environment can be introduced later without a breaking change.<br>Isolated v2 SKUs and app_service_environment_id imply each other, which<br>a lifecycle precondition enforces, following the precondition already<br>used in the vnet module.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- chore(appservice): constrain azurerm with ~> instead of an open >=<br><br>">= 4.50.0" is unbounded, so a fresh init resolves azurerm 5.0.1 while<br>the examples are capped at ~> 4.68 and run 4.81. Modules were being<br>validated against a different major than the one they are consumed at.<br><br>"~> 4.50" keeps resolution inside 4.x, which is what the examples use,<br>while still allowing minor upgrades. Note the trailing-zero form<br>("~> 4.50.0") pins to a single minor and is what broke the examples in<br>0d3f0ba, so it is deliberately not used here.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>