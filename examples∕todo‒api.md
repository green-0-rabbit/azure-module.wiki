# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "examples_todo_api" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=examples/todo-api/v1.1.2"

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
| <a name="module_acr"></a> [acr](#module\_acr) | ../../acr | n/a |
| <a name="module_ai_foundry"></a> [ai\_foundry](#module\_ai\_foundry) | ../../aifoundry | n/a |
| <a name="module_container_app_environment"></a> [container\_app\_environment](#module\_container\_app\_environment) | ../../acaenv | n/a |
| <a name="module_devbox_windows_vm"></a> [devbox\_windows\_vm](#module\_devbox\_windows\_vm) | ../../devbox | n/a |
| <a name="module_keyvault"></a> [keyvault](#module\_keyvault) | ../../keyvault | n/a |
| <a name="module_postgres"></a> [postgres](#module\_postgres) | ../../pgflexserver | n/a |
| <a name="module_storage"></a> [storage](#module\_storage) | ../../storageaccount | n/a |
| <a name="module_todo_app_api"></a> [todo\_app\_api](#module\_todo\_app\_api) | ../../aca | n/a |
| <a name="module_vnet_spoke"></a> [vnet\_spoke](#module\_vnet\_spoke) | ../../vnet | n/a |

## Resources

| Name | Type |
|------|------|
| [azurerm_postgresql_flexible_server_active_directory_administrator.aad_admin](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/postgresql_flexible_server_active_directory_administrator) | resource |
| [azurerm_private_dns_a_record.aca_apex](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_a_record) | resource |
| [azurerm_private_dns_a_record.aca_wildcard](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_a_record) | resource |
| [azurerm_private_dns_zone.aca](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_private_dns_zone.acr](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_private_dns_zone.aifoundry](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_private_dns_zone.blob](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_private_dns_zone.dev_zone](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_private_dns_zone.keyvault](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_private_dns_zone.postgres](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_resource_group.rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |
| [azurerm_role_assignment.openai_user](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.storage_blob_data_contributor](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_storage_container.todo](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_container) | resource |
| [azurerm_client_config.current](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/client_config) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_aca_private_endpoint_ip"></a> [aca\_private\_endpoint\_ip](#input\_aca\_private\_endpoint\_ip) | Static IP address for the ACA Private Endpoint. | `string` | n/a | yes |
| <a name="input_acr_name"></a> [acr\_name](#input\_acr\_name) | Name of the Azure Container Registry. | `string` | n/a | yes |
| <a name="input_admin_password"></a> [admin\_password](#input\_admin\_password) | n/a | `string` | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | Deployment environment (e.g., dev, staging, prod). | `string` | n/a | yes |
| <a name="input_key_vault_name"></a> [key\_vault\_name](#input\_key\_vault\_name) | Name of the Azure Key Vault. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for deployed resources. | `string` | n/a | yes |
| <a name="input_postgres_administrator_login"></a> [postgres\_administrator\_login](#input\_postgres\_administrator\_login) | The Administrator Login for the PostgreSQL Flexible Server. | `string` | n/a | yes |
| <a name="input_private_dns_zone_name"></a> [private\_dns\_zone\_name](#input\_private\_dns\_zone\_name) | Custom private DNS zone name (e.g. dev-example.io). | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Project name for tagging and naming. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Name of the Azure resource group. | `string` | n/a | yes |
| <a name="input_spoke_vnet_address_space"></a> [spoke\_vnet\_address\_space](#input\_spoke\_vnet\_address\_space) | The address space for the spoke virtual network. | `list(string)` | n/a | yes |
| <a name="input_spoke_vnet_name"></a> [spoke\_vnet\_name](#input\_spoke\_vnet\_name) | The name of the spoke virtual network. | `string` | n/a | yes |
| <a name="input_spoke_vnet_subnets"></a> [spoke\_vnet\_subnets](#input\_spoke\_vnet\_subnets) | Subnets to create inside the spoke virtual network. | <pre>map(object({<br/>    subnet_address_prefix                         = list(string)<br/>    service_endpoints                             = optional(list(string), [])<br/>    private_link_service_network_policies_enabled = optional(bool, true)<br/>    firewall_enabled                              = optional(bool, false)<br/>    delegation = optional(object({<br/>      name = optional(string)<br/>      service_delegation = optional(object({<br/>        name    = optional(string)<br/>        actions = optional(list(string))<br/>      }))<br/>    }))<br/><br/>    nsg_inbound_rules = optional(map(object({<br/>      priority                   = number<br/>      direction                  = optional(string, "Inbound")<br/>      access                     = optional(string, "Allow")<br/>      protocol                   = optional(string, "Tcp")<br/>      source_port_range          = optional(string, "*")<br/>      destination_port_range     = optional(string, "*")<br/>      destination_port_ranges    = optional(set(string), [])<br/>      source_address_prefix      = optional(string)<br/>      source_address_prefixes    = optional(set(string), [])<br/>      destination_address_prefix = optional(string)<br/>      description                = optional(string)<br/>    })), {})<br/><br/>    nsg_outbound_rules = optional(map(object({<br/>      priority                   = number<br/>      direction                  = optional(string, "Outbound")<br/>      access                     = optional(string, "Allow")<br/>      protocol                   = optional(string, "Tcp")<br/>      source_port_range          = optional(string, "*")<br/>      destination_port_range     = optional(string, "*")<br/>      source_address_prefix      = optional(string)<br/>      source_address_prefixes    = optional(set(string), [])<br/>      destination_address_prefix = optional(string)<br/>      description                = optional(string)<br/>    })), {})<br/>  }))</pre> | n/a | yes |
| <a name="input_storage_account_name"></a> [storage\_account\_name](#input\_storage\_account\_name) | Name of the Azure Storage Account. | `string` | n/a | yes |
| <a name="input_storage_container_name"></a> [storage\_container\_name](#input\_storage\_container\_name) | Storage container name for app assets. | `string` | n/a | yes |
| <a name="input_subscription_id"></a> [subscription\_id](#input\_subscription\_id) | Every tf-*-ex recipe passes -var="subscription\_id=${ARM\_SUBSCRIPTION\_ID}", so the root module has to declare it or Terraform rejects the value as undeclared. aca-simple already does. | `any` | n/a | yes |
| <a name="input_admin_username"></a> [admin\_username](#input\_admin\_username) | n/a | `string` | `"bastionadmin"` | no |
| <a name="input_app_port"></a> [app\_port](#input\_app\_port) | Application port for the todo-api container. | `string` | `"3001"` | no |
| <a name="input_enable_windows_devbox"></a> [enable\_windows\_devbox](#input\_enable\_windows\_devbox) | Enable Windows DevBox VM deployment. | `bool` | `true` | no |
| <a name="input_key_vault_allowed_ip_ranges"></a> [key\_vault\_allowed\_ip\_ranges](#input\_key\_vault\_allowed\_ip\_ranges) | Allowed public CIDR ranges for Key Vault firewall (populate from automated Azure DevOps hosted-agent IP range updates). | `list(string)` | `[]` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Common tags applied to resources. | `map(string)` | `{}` | no |
| <a name="input_windows_devbox_custom_image_id"></a> [windows\_devbox\_custom\_image\_id](#input\_windows\_devbox\_custom\_image\_id) | Optional custom image ID for the Windows DevBox. | `string` | `null` | no |
| <a name="input_windows_devbox_enable_wsl_bootstrap"></a> [windows\_devbox\_enable\_wsl\_bootstrap](#input\_windows\_devbox\_enable\_wsl\_bootstrap) | Run first-boot bootstrap to install VS Code, WSL Ubuntu, and base toolchain. | `bool` | `true` | no |
| <a name="input_windows_devbox_image_offer"></a> [windows\_devbox\_image\_offer](#input\_windows\_devbox\_image\_offer) | Fallback marketplace image offer. | `string` | `"windows-11"` | no |
| <a name="input_windows_devbox_image_publisher"></a> [windows\_devbox\_image\_publisher](#input\_windows\_devbox\_image\_publisher) | Fallback marketplace image publisher. | `string` | `"MicrosoftWindowsDesktop"` | no |
| <a name="input_windows_devbox_image_sku"></a> [windows\_devbox\_image\_sku](#input\_windows\_devbox\_image\_sku) | Fallback marketplace image SKU. | `string` | `"win11-25h2-pro"` | no |
| <a name="input_windows_devbox_vm_size"></a> [windows\_devbox\_vm\_size](#input\_windows\_devbox\_vm\_size) | VM size for the Windows DevBox. | `string` | `"Standard_D2s_v3"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_ai_foundry_id"></a> [ai\_foundry\_id](#output\_ai\_foundry\_id) | AI Foundry ID. |
| <a name="output_ai_foundry_name"></a> [ai\_foundry\_name](#output\_ai\_foundry\_name) | AI Foundry Name. |
| <a name="output_container_app_environment_id"></a> [container\_app\_environment\_id](#output\_container\_app\_environment\_id) | ID of the Container App Environment. |
| <a name="output_key_vault_id"></a> [key\_vault\_id](#output\_key\_vault\_id) | Key Vault ID. |
| <a name="output_postgres_fqdn"></a> [postgres\_fqdn](#output\_postgres\_fqdn) | FQDN of the PostgreSQL Flexible Server. |
| <a name="output_postgres_server_name"></a> [postgres\_server\_name](#output\_postgres\_server\_name) | Name of the PostgreSQL Flexible Server. |
| <a name="output_storage_account_name"></a> [storage\_account\_name](#output\_storage\_account\_name) | Name of the storage account. |
| <a name="output_todo_api_fqdn"></a> [todo\_api\_fqdn](#output\_todo\_api\_fqdn) | FQDN of the todo-api Container App. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.2` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #25](https://github.com/green-0-rabbit/azure-module/pull/25)** - fix(aca): make the AcrPull count plan-safe
- fix(examples): declare subscription_id in todo-api<br><br>Every tf-*-ex recipe passes -var="subscription_id=${ARM_SUBSCRIPTION_ID}",<br>but todo-api never declared the variable, so any plan or apply through<br>the recipes failed before reaching Terraform's graph:<br><br>  Error: Value for undeclared variable<br>  A variable named "subscription_id" was assigned on the command line,<br>  but the root module does not declare a variable of that name.<br><br>aca-simple already declares it. Unrelated to the aca count fix, but it<br>had to be fixed to verify that one against this example.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

## `v1.1.1` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #22](https://github.com/green-0-rabbit/azure-module/pull/22)** - fix(examples): raise azurerm floor so examples can resolve providers
- fix(examples): raise azurerm floor so examples can resolve providers<br><br>Both examples pinned "~> 4.50.0", which resolves to >= 4.50.0, < 4.51.0.<br>Both consume ../../acaenv, which now requires >= 4.68.0 for the<br>certificate_key_vault block, leaving the constraints unsatisfiable:<br><br>  Finding hashicorp/azurerm versions matching<br>  ">= 4.50.0, ~> 4.50.0, >= 4.68.0"...<br>  no available releases match the given constraints<br><br>Neither example could init, so neither could plan or apply.<br><br>Use "~> 4.68" rather than "~> 4.68.0" so a future module-level floor<br>bump within 4.x does not break them the same way.<br><br>CI did not catch this: dir_names_max_depth 1 collapses examples/<name><br>to the dir `examples`, which holds no .tf files and validates trivially.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

## `v1.1.0` (2026-02-18)

- :twisted_rightwards_arrows:**[PR #14](https://github.com/green-0-rabbit/azure-module/pull/14)** - feat: Add network ACLs configuration for Key Vault and enable public network access

## `v1.0.0` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/green-0-rabbit/azure-module/pull/10)** - Feat/ex todo api
- feat: Add example deployment recipes and enhance README<br><br>- Introduced example deployment recipes in terraform.instructions.md for initializing, planning, and applying examples.<br>- Created a new README.md file detailing available modules, usage with Git tags, prerequisites, and local example execution steps.<br>- Updated .gitignore to include .env for secrets management.<br>- Modified AI Foundry configurations to use a simplified subdomain naming convention.<br>- Added setup script for managing admin password in environment variables.<br>- Implemented a new example for the todo-api, including configurations for Azure Container Apps, PostgreSQL, Key Vault, and networking.<br>- Created necessary Terraform files for the todo-api example, including variables, outputs, and resource definitions.<br>- Enhanced justfile with environment setup and example execution commands.
- feat: Add Terraform instructions, update examples, and refactor scripts
- feat: Update ACR name and add NSG inbound rules for RDP in dev.tfvars; refactor image and identity references in aca.tf
- feat: Refactor identity management in todo API example; update role assignments and outputs
- feat: Remove NSG inbound rules for RDP and update PostgreSQL DNS zone name in todo API example