# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aca" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=aca/v1.3.1"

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
| [azapi_resource.auth_config](https://registry.terraform.io/providers/azure/azapi/latest/docs/resources/resource) | resource |
| [azurerm_container_app.app](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/container_app) | resource |
| [azurerm_container_app_custom_domain.custom_domain](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/container_app_custom_domain) | resource |
| [azurerm_role_assignment.acr_pull_uai](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.kv_pull_uai](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_user_assigned_identity.aca_identity](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/user_assigned_identity) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_app_config"></a> [app\_config](#input\_app\_config) | n/a | <pre>object({<br/>    name                         = optional(string, "default-app")<br/>    revision_mode                = optional(string, "Single")<br/>    workload_profile_name        = optional(string, "Consumption")<br/>    container_app_environment_id = string<br/>  })</pre> | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | n/a | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region for the environment (must be Switzerland North/West). | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | n/a | `string` | n/a | yes |
| <a name="input_template"></a> [template](#input\_template) | n/a | <pre>object({<br/>    containers = list(object({<br/>      name    = string<br/>      image   = string<br/>      cpu     = optional(number, 0.25)<br/>      memory  = optional(string, "0.5Gi")<br/>      command = optional(list(string))<br/>      args    = optional(list(string))<br/>      env = optional(list(object({<br/>        name        = string<br/>        value       = optional(string)<br/>        secret_name = optional(string)<br/>      })), [])<br/>      volume_mounts = optional(list(object({<br/>        name = string<br/>        path = string<br/>      })), [])<br/>      liveness_probe = optional(object({<br/>        failure_count_threshold = optional(number)<br/>        header = optional(list(object({<br/>          name  = string<br/>          value = string<br/>        })), [])<br/>        host             = optional(string)<br/>        initial_delay    = optional(number, 15)<br/>        interval_seconds = optional(number, 10)<br/>        path             = optional(string)<br/>        port             = number<br/>        timeout          = optional(number, 5)<br/>        transport        = string<br/>      }))<br/>      readiness_probe = optional(object({<br/>        failure_count_threshold = optional(number)<br/>        header = optional(list(object({<br/>          name  = string<br/>          value = string<br/>        })), [])<br/>        host                    = optional(string)<br/>        interval_seconds        = optional(number, 10)<br/>        path                    = optional(string)<br/>        port                    = number<br/>        success_count_threshold = optional(number, 3)<br/>        timeout                 = optional(number, 5)<br/>        transport               = string<br/>      }))<br/>      startup_probe = optional(object({<br/>        failure_count_threshold = optional(number)<br/>        header = optional(list(object({<br/>          name  = string<br/>          value = string<br/>        })), [])<br/>        host             = optional(string)<br/>        interval_seconds = optional(number, 10)<br/>        path             = optional(string)<br/>        port             = number<br/>        timeout          = optional(number, 5)<br/>        transport        = string<br/>      }))<br/>    }))<br/>    min_replicas = optional(number, 0)<br/>    max_replicas = optional(number, 10)<br/>    volumes = optional(list(object({<br/>      name         = string<br/>      storage_type = optional(string, "EmptyDir")<br/>      storage_name = optional(string)<br/>    })), [])<br/>  })</pre> | n/a | yes |
| <a name="input_acr_config"></a> [acr\_config](#input\_acr\_config) | Configuration for the Azure Container Registry, including its FQDN, Resource ID, and whether to create AcrPull role assignment. | <pre>object({<br/>    registry_fqdn          = string<br/>    acr_id                 = optional(string)<br/>    create_role_assignment = optional(bool, true)<br/>    use_managed_identity   = optional(bool, true)<br/>    username               = optional(string)<br/>    password_secret_name   = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_auth"></a> [auth](#input\_auth) | Authentication configuration for the Container App. | <pre>object({<br/>    identity_providers = optional(object({<br/>      azure_active_directory = optional(object({<br/>        registration = object({<br/>          client_id                  = string<br/>          client_secret_setting_name = optional(string)<br/>        })<br/>        tenant_id = optional(string)<br/>      }))<br/>      custom_open_id_connect_providers = optional(map(object({<br/>        enabled = optional(bool, true)<br/>        registration = object({<br/>          client_id = string<br/>          client_credential = optional(object({<br/>            method                     = optional(string)<br/>            client_secret_setting_name = optional(string)<br/>          }))<br/>          open_id_connect_configuration = optional(object({<br/>            authorization_endpoint           = optional(string)<br/>            token_endpoint                   = optional(string)<br/>            issuer                           = optional(string)<br/>            certification_uri                = optional(string)<br/>            well_known_open_id_configuration = optional(string)<br/>          }))<br/>        })<br/>        login = optional(object({<br/>          name_claim_type = optional(string)<br/>          scopes          = optional(list(string))<br/>        }))<br/>      })))<br/>    }))<br/>    global_validation = optional(object({<br/>      unauthenticated_client_action = optional(string, "RedirectToLoginPage")<br/>      excluded_paths                = optional(list(string), [])<br/>    }))<br/>  })</pre> | `null` | no |
| <a name="input_custom_domain"></a> [custom\_domain](#input\_custom\_domain) | Custom domain configuration for the container app | <pre>object({<br/>    name                     = string<br/>    certificate_id           = optional(string)<br/>    certificate_binding_type = optional(string)<br/>  })</pre> | `null` | no |
| <a name="input_ingress"></a> [ingress](#input\_ingress) | n/a | <pre>object({<br/>    allow_insecure_connections = optional(bool, false)<br/>    external_enabled           = optional(bool, false)<br/>    target_port                = optional(number, 8080)<br/>    transport                  = optional(string, "auto")<br/>    client_certificate_mode    = optional(string, "ignore")<br/>    traffic_weight = optional(list(object({<br/>      latest_revision = optional(bool, true)<br/>      percentage      = optional(number, 100)<br/>      label           = optional(string)<br/>      })), [{<br/>      latest_revision = true<br/>      percentage      = 100<br/>    }])<br/>  })</pre> | `null` | no |
| <a name="input_kv_config"></a> [kv\_config](#input\_kv\_config) | Configuration for Key Vault integration, including Key Vault Resource ID and whether to create Key Vault Secrets User role assignment. | <pre>object({<br/>    kv_id                  = string<br/>    create_role_assignment = optional(bool, true)<br/>  })</pre> | `null` | no |
| <a name="input_secrets"></a> [secrets](#input\_secrets) | List of secrets to be used by the Container App. Can be a value or a Key Vault reference. | <pre>list(object({<br/>    name                = string<br/>    value               = optional(string)<br/>    key_vault_secret_id = optional(string)<br/>    identity            = optional(string)<br/>  }))</pre> | `[]` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | n/a | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_app_fqdn"></a> [app\_fqdn](#output\_app\_fqdn) | For internal ingress, Azure still provides an FQDN that resolves privately in the VNet |
| <a name="output_app_id"></a> [app\_id](#output\_app\_id) | n/a |
| <a name="output_app_name"></a> [app\_name](#output\_app\_name) | n/a |
| <a name="output_identity_client_id"></a> [identity\_client\_id](#output\_identity\_client\_id) | The client ID of the module-managed User Assigned Identity. |
| <a name="output_identity_name"></a> [identity\_name](#output\_identity\_name) | The name of the module-managed User Assigned Identity. |
| <a name="output_principal_id"></a> [principal\_id](#output\_principal\_id) | The Principal ID of the module-managed User Assigned Identity. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.3.1` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #25](https://github.com/green-0-rabbit/azure-module/pull/25)** - fix(aca): make the AcrPull count plan-safe
- fix(aca): make the AcrPull count plan-safe<br><br>The role assignment sized its count on acr_config.acr_id being non-null.<br>Callers pass module.acr.id, which is unknown until the registry exists,<br>so Terraform cannot determine the instance count and a clean plan fails:<br><br>  Error: Invalid count argument<br>  The "count" value depends on resource attributes that cannot be<br>  determined until apply.<br><br>examples/todo-api hits this, since it passes acr_id = module.acr.id. It<br>only works today where the registry is already in state, which is why it<br>went unnoticed.<br><br>Gate the count on the statically known flags and enforce acr_id through a<br>validation on acr_config instead.<br><br>Behaviour change worth a major tag: acr_config with use_managed_identity<br>and create_role_assignment both effectively true, but no acr_id, used to<br>create nothing. It is now rejected at plan time, and the error points at<br>create_role_assignment = false as the way to express that intent.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>

## `v1.3.0` (2026-03-30)

- :twisted_rightwards_arrows:**[PR #16](https://github.com/green-0-rabbit/azure-module/pull/16)** - feat(aca): Enhance ACR configuration to support managed identity and optional credentials
- feat: Enhance ACR configuration to support managed identity and optional credentials

## `v1.2.0` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #11](https://github.com/green-0-rabbit/azure-module/pull/11)** - feat: Update location validation to include Northeurope for Azure region
- feat: Update location validation to include Northeurope for Azure regions

## `v1.1.0` (2026-02-17)

- :twisted_rightwards_arrows:**[PR #10](https://github.com/green-0-rabbit/azure-module/pull/10)** - Feat/ex todo api
- feat: Add Terraform instructions, update examples, and refactor scripts
- feat: Update ACR name and add NSG inbound rules for RDP in dev.tfvars; refactor image and identity references in aca.tf
- feat: Refactor identity management in todo API example; update role assignments and outputs

## `v1.0.0` (2026-02-12)

- :twisted_rightwards_arrows:**[PR #8](https://github.com/green-0-rabbit/azure-module/pull/8)** - feat: Implement Azure Container App module with managed identity
- feat: Implement Azure Container App module with managed identity and role assignments