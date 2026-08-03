# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "examples_aca_simple" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=examples/aca-simple/v1.1.2"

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
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | ~> 4.68 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | ~> 4.68 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_bastion_vm"></a> [bastion\_vm](#module\_bastion\_vm) | ../../bastion | n/a |
| <a name="module_container_app_environment"></a> [container\_app\_environment](#module\_container\_app\_environment) | ../../acaenv | n/a |
| <a name="module_frontend_app"></a> [frontend\_app](#module\_frontend\_app) | ../../aca | n/a |
| <a name="module_showcase_app"></a> [showcase\_app](#module\_showcase\_app) | ../../aca | n/a |
| <a name="module_vnet_spoke"></a> [vnet\_spoke](#module\_vnet\_spoke) | ../../vnet | n/a |

## Resources

| Name | Type |
|------|------|
| [azurerm_private_dns_zone.aca](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_private_dns_zone.custom_domain](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_resource_group.rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_aca_private_endpoint_ip"></a> [aca\_private\_endpoint\_ip](#input\_aca\_private\_endpoint\_ip) | Static IP address for the ACA Private Endpoint. | `string` | n/a | yes |
| <a name="input_admin_username"></a> [admin\_username](#input\_admin\_username) | n/a | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Project name for tagging and naming. | `string` | n/a | yes |
| <a name="input_spoke_vnet_name"></a> [spoke\_vnet\_name](#input\_spoke\_vnet\_name) | The name of the spoke virtual network. | `string` | n/a | yes |
| <a name="input_spoke_vnet_subnets"></a> [spoke\_vnet\_subnets](#input\_spoke\_vnet\_subnets) | Subnets to create inside the spoke virtual network. | <pre>map(object({<br/>    subnet_address_prefix                         = list(string)<br/>    service_endpoints                             = optional(list(string), [])<br/>    private_link_service_network_policies_enabled = optional(bool, true)<br/>    firewall_enabled                              = optional(bool, false)<br/>    delegation = optional(object({<br/>      name = optional(string)<br/>      service_delegation = optional(object({<br/>        name    = optional(string)<br/>        actions = optional(list(string))<br/>      }))<br/>    }))<br/><br/>    nsg_inbound_rules = optional(map(object({<br/>      priority                   = number<br/>      direction                  = optional(string, "Inbound")<br/>      access                     = optional(string, "Allow")<br/>      protocol                   = optional(string, "Tcp")<br/>      source_port_range          = optional(string, "*")<br/>      destination_port_range     = optional(string, "*")<br/>      destination_port_ranges    = optional(set(string), [])<br/>      source_address_prefix      = optional(string)<br/>      source_address_prefixes    = optional(set(string), [])<br/>      destination_address_prefix = optional(string)<br/>      description                = optional(string)<br/>    })), {})<br/><br/>    nsg_outbound_rules = optional(map(object({<br/>      priority                   = number<br/>      direction                  = optional(string, "Outbound")<br/>      access                     = optional(string, "Allow")<br/>      protocol                   = optional(string, "Tcp")<br/>      source_port_range          = optional(string, "*")<br/>      destination_port_range     = optional(string, "*")<br/>      source_address_prefix      = optional(string)<br/>      source_address_prefixes    = optional(set(string), [])<br/>      destination_address_prefix = optional(string)<br/>      description                = optional(string)<br/>    })), {})<br/>  }))</pre> | n/a | yes |
| <a name="input_subscription_id"></a> [subscription\_id](#input\_subscription\_id) | n/a | `any` | n/a | yes |
| <a name="input_admin_password"></a> [admin\_password](#input\_admin\_password) | n/a | `string` | `null` | no |
| <a name="input_app_port"></a> [app\_port](#input\_app\_port) | Application port for the todo-api container. | `string` | `"3001"` | no |
| <a name="input_devbox_admin_password_secret_name"></a> [devbox\_admin\_password\_secret\_name](#input\_devbox\_admin\_password\_secret\_name) | Key Vault secret name for the generated Windows DevBox admin password. | `string` | `"devbox-admin-password"` | no |
| <a name="input_env"></a> [env](#input\_env) | Deployment environment name for tagging. | `string` | `"preview"` | no |
| <a name="input_ip_restrictions"></a> [ip\_restrictions](#input\_ip\_restrictions) | n/a | <pre>set(object({<br/>    address : string<br/>    name : string<br/>  }))</pre> | `[]` | no |
| <a name="input_location"></a> [location](#input\_location) | n/a | `string` | `"westeurope"` | no |
| <a name="input_private_dns_zone_name"></a> [private\_dns\_zone\_name](#input\_private\_dns\_zone\_name) | Custom private DNS zone name. | `string` | `""` | no |
| <a name="input_remote_acr_config"></a> [remote\_acr\_config](#input\_remote\_acr\_config) | n/a | <pre>object({<br/>    username = string<br/>    fqdn     = string<br/>    images   = list(string)<br/>  })</pre> | `null` | no |
| <a name="input_remote_acr_password"></a> [remote\_acr\_password](#input\_remote\_acr\_password) | n/a | `string` | `null` | no |
| <a name="input_rg_prefix"></a> [rg\_prefix](#input\_rg\_prefix) | n/a | `string` | `"preview"` | no |
| <a name="input_route_custom_domain_certificate_blob_base64"></a> [route\_custom\_domain\_certificate\_blob\_base64](#input\_route\_custom\_domain\_certificate\_blob\_base64) | Base64 encoded PFX certificate for the route custom domain. | `string` | `""` | no |
| <a name="input_route_custom_domain_certificate_password"></a> [route\_custom\_domain\_certificate\_password](#input\_route\_custom\_domain\_certificate\_password) | Password for the route custom domain PFX certificate. | `string` | `""` | no |
| <a name="input_route_custom_domain_name"></a> [route\_custom\_domain\_name](#input\_route\_custom\_domain\_name) | Optional environment route custom domain FQDN (for example, approuter-preview.internal.example.com). | `string` | `""` | no |
| <a name="input_spoke_vnet_address_space"></a> [spoke\_vnet\_address\_space](#input\_spoke\_vnet\_address\_space) | The address space for the spoke virtual network. | `list(string)` | <pre>[<br/>  "10.2.0.0/16"<br/>]</pre> | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Common tags applied to resources. | `map(string)` | `{}` | no |
| <a name="input_tenant_id"></a> [tenant\_id](#input\_tenant\_id) | n/a | `string` | `""` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bastion_private_ip"></a> [bastion\_private\_ip](#output\_bastion\_private\_ip) | n/a |
| <a name="output_bastion_public_ip"></a> [bastion\_public\_ip](#output\_bastion\_public\_ip) | n/a |
| <a name="output_container_app_environment_id"></a> [container\_app\_environment\_id](#output\_container\_app\_environment\_id) | ID of the Container App Environment. |
| <a name="output_frontend_fqdn"></a> [frontend\_fqdn](#output\_frontend\_fqdn) | FQDN of the frontend Container App. |
| <a name="output_route_config_fqdn"></a> [route\_config\_fqdn](#output\_route\_config\_fqdn) | Environment-level route config FQDN used for path-based routing validation. |
| <a name="output_route_custom_domain_name"></a> [route\_custom\_domain\_name](#output\_route\_custom\_domain\_name) | Configured custom domain for the environment route config when enabled. |
| <a name="output_showcase_fqdn"></a> [showcase\_fqdn](#output\_showcase\_fqdn) | FQDN of the showcase Container App. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.2` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #22](https://github.com/green-0-rabbit/azure-module/pull/22)** - fix(examples): raise azurerm floor so examples can resolve providers
- fix(examples): raise azurerm floor so examples can resolve providers<br><br>Both examples pinned "~> 4.50.0", which resolves to >= 4.50.0, < 4.51.0.<br>Both consume ../../acaenv, which now requires >= 4.68.0 for the<br>certificate_key_vault block, leaving the constraints unsatisfiable:<br><br>  Finding hashicorp/azurerm versions matching<br>  ">= 4.50.0, ~> 4.50.0, >= 4.68.0"...<br>  no available releases match the given constraints<br><br>Neither example could init, so neither could plan or apply.<br><br>Use "~> 4.68" rather than "~> 4.68.0" so a future module-level floor<br>bump within 4.x does not break them the same way.<br><br>CI did not catch this: dir_names_max_depth 1 collapses examples/<name><br>to the dir `examples`, which holds no .tf files and validates trivially.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

## `v1.1.1` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #20](https://github.com/green-0-rabbit/azure-module/pull/20)** - feat(acaenv): support Key Vault sourced environment certificates
- style(examples): apply terraform fmt to aca-simple<br><br>Whitespace only. These are pre-existing formatting violations on main<br>that `just tf-fmt` rewrites on every commit, so they resurface in the<br>working tree until they are committed.<br><br>Not caught by CI: the changed-files matrix uses dir_names_max_depth 1,<br>so examples/aca-simple collapses to the dir `examples`, which holds no<br>.tf files and validates trivially.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

## `v1.1.0` (2026-04-15)

- :twisted_rightwards_arrows:**[PR #19](https://github.com/green-0-rabbit/azure-module/pull/19)** - feat(acaenv): Implement environment-level HTTP route configurations with custom domains and routing rules

## `v1.0.0` (2026-04-15)

- :twisted_rightwards_arrows:**[PR #18](https://github.com/green-0-rabbit/azure-module/pull/18)** - feat: Add Azure Container Apps and related infrastructure configuration