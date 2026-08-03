# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "examples_webapp_simple" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=examples/webapp-simple/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.5.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | ~> 4.68 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | ~> 4.68 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_acr"></a> [acr](#module\_acr) | ../../acr | n/a |
| <a name="module_app_service_environment"></a> [app\_service\_environment](#module\_app\_service\_environment) | ../../appserviceenv | n/a |
| <a name="module_app_service_plan"></a> [app\_service\_plan](#module\_app\_service\_plan) | ../../appserviceplan | n/a |
| <a name="module_bastion_vm"></a> [bastion\_vm](#module\_bastion\_vm) | ../../bastion | n/a |
| <a name="module_hello_world"></a> [hello\_world](#module\_hello\_world) | ../../webapp | n/a |
| <a name="module_keyvault"></a> [keyvault](#module\_keyvault) | ../../keyvault | n/a |
| <a name="module_vnet_spoke"></a> [vnet\_spoke](#module\_vnet\_spoke) | ../../vnet | n/a |

## Resources

| Name | Type |
|------|------|
| [azurerm_key_vault_secret.demo](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/key_vault_secret) | resource |
| [azurerm_private_dns_a_record.ase_root](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_a_record) | resource |
| [azurerm_private_dns_a_record.ase_scm_wildcard](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_a_record) | resource |
| [azurerm_private_dns_a_record.ase_wildcard](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_a_record) | resource |
| [azurerm_private_dns_zone.acr](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_private_dns_zone.ase](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_private_dns_zone.keyvault](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone) | resource |
| [azurerm_resource_group.rg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/resource_group) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_acr_name"></a> [acr\_name](#input\_acr\_name) | ACR name. Globally unique, 5-50 alphanumeric characters. | `string` | n/a | yes |
| <a name="input_admin_username"></a> [admin\_username](#input\_admin\_username) | Admin username for the bastion VM used to reach the private app. | `string` | n/a | yes |
| <a name="input_key_vault_name"></a> [key\_vault\_name](#input\_key\_vault\_name) | Key Vault name. Globally unique, 3-24 alphanumeric characters and hyphens. | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Project name for tagging and naming. | `string` | n/a | yes |
| <a name="input_spoke_vnet_name"></a> [spoke\_vnet\_name](#input\_spoke\_vnet\_name) | The name of the spoke virtual network. | `string` | n/a | yes |
| <a name="input_spoke_vnet_subnets"></a> [spoke\_vnet\_subnets](#input\_spoke\_vnet\_subnets) | Subnets to create inside the spoke virtual network. AseSubnet must be delegated to Microsoft.Web/hostingEnvironments. | <pre>map(object({<br/>    subnet_address_prefix                         = list(string)<br/>    service_endpoints                             = optional(list(string), [])<br/>    private_link_service_network_policies_enabled = optional(bool, true)<br/>    firewall_enabled                              = optional(bool, false)<br/>    delegation = optional(object({<br/>      name = optional(string)<br/>      service_delegation = optional(object({<br/>        name    = optional(string)<br/>        actions = optional(list(string))<br/>      }))<br/>    }))<br/><br/>    # These must be declared here even though the vnet module also declares them: Terraform<br/>    # silently drops object attributes that are not in the declared type, so omitting them makes<br/>    # any nsg rules in dev.tfvars disappear without an error.<br/>    nsg_inbound_rules = optional(map(object({<br/>      priority                   = number<br/>      direction                  = optional(string, "Inbound")<br/>      access                     = optional(string, "Allow")<br/>      protocol                   = optional(string, "Tcp")<br/>      source_port_range          = optional(string, "*")<br/>      destination_port_range     = optional(string, "*")<br/>      destination_port_ranges    = optional(set(string), [])<br/>      source_address_prefix      = optional(string)<br/>      source_address_prefixes    = optional(set(string), [])<br/>      destination_address_prefix = optional(string)<br/>      description                = optional(string)<br/>    })), {})<br/><br/>    nsg_outbound_rules = optional(map(object({<br/>      priority                   = number<br/>      direction                  = optional(string, "Outbound")<br/>      access                     = optional(string, "Allow")<br/>      protocol                   = optional(string, "Tcp")<br/>      source_port_range          = optional(string, "*")<br/>      destination_port_range     = optional(string, "*")<br/>      destination_port_ranges    = optional(set(string), [])<br/>      source_address_prefix      = optional(string)<br/>      source_address_prefixes    = optional(set(string), [])<br/>      destination_address_prefix = optional(string)<br/>      description                = optional(string)<br/>    })), {})<br/>  }))</pre> | n/a | yes |
| <a name="input_subscription_id"></a> [subscription\_id](#input\_subscription\_id) | n/a | `any` | n/a | yes |
| <a name="input_admin_password"></a> [admin\_password](#input\_admin\_password) | n/a | `string` | `null` | no |
| <a name="input_app_port"></a> [app\_port](#input\_app\_port) | Port the container listens on. App Service needs this told to it explicitly for custom containers. | `string` | `"80"` | no |
| <a name="input_ase_domain_suffix"></a> [ase\_domain\_suffix](#input\_ase\_domain\_suffix) | Domain the App Service Environment's DNS suffix sits under. Differs by cloud, for example appserviceenvironment.us in Azure Government. | `string` | `"appserviceenvironment.net"` | no |
| <a name="input_demo_secret_name"></a> [demo\_secret\_name](#input\_demo\_secret\_name) | Name of the secret the app reads through a Key Vault reference. | `string` | `"demo-secret"` | no |
| <a name="input_env"></a> [env](#input\_env) | Deployment environment name. | `string` | `"preview"` | no |
| <a name="input_hello_world_image"></a> [hello\_world\_image](#input\_hello\_world\_image) | Image and tag to run, as stored in the ACR. Import it before applying; see README.md. | `string` | `"hello-world:latest"` | no |
| <a name="input_location"></a> [location](#input\_location) | Azure region. Must support App Service Environment v3 and Isolated v2. | `string` | `"westeurope"` | no |
| <a name="input_spoke_vnet_address_space"></a> [spoke\_vnet\_address\_space](#input\_spoke\_vnet\_address\_space) | The address space for the spoke virtual network. | `list(string)` | <pre>[<br/>  "10.3.0.0/16"<br/>]</pre> | no |
| <a name="input_tags"></a> [tags](#input\_tags) | Common tags applied to resources. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_acr_login_server"></a> [acr\_login\_server](#output\_acr\_login\_server) | ACR login server. Import the image here before applying the web app. |
| <a name="output_ase_dns_suffix"></a> [ase\_dns\_suffix](#output\_ase\_dns\_suffix) | DNS suffix of the App Service Environment |
| <a name="output_ase_ilb_ip"></a> [ase\_ilb\_ip](#output\_ase\_ilb\_ip) | Internal load balancer IP every app in the environment resolves to |
| <a name="output_bastion_private_ip"></a> [bastion\_private\_ip](#output\_bastion\_private\_ip) | n/a |
| <a name="output_bastion_public_ip"></a> [bastion\_public\_ip](#output\_bastion\_public\_ip) | Public IP of the bastion VM, used by the vm-exec-example recipe |
| <a name="output_key_vault_uri"></a> [key\_vault\_uri](#output\_key\_vault\_uri) | Key Vault the app resolves its DEMO\_SECRET reference from |
| <a name="output_webapp_hostname"></a> [webapp\_hostname](#output\_webapp\_hostname) | Hostname of the web app. Resolves only from inside the VNet. |
| <a name="output_webapp_principal_id"></a> [webapp\_principal\_id](#output\_webapp\_principal\_id) | Principal ID of the app identity holding AcrPull on the registry |
| <a name="output_webapp_url"></a> [webapp\_url](#output\_webapp\_url) | URL to curl from the bastion VM |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-08-03)

- :twisted_rightwards_arrows:**[PR #24](https://github.com/green-0-rabbit/azure-module/pull/24)** - feat: add App Service modules (plan, environment, web app) with a validated example
- feat(examples): add webapp-simple<br><br>Deploys a Linux web app running a container from a private ACR, on an<br>Isolated v2 plan inside an internal App Service Environment v3. Exercises<br>all three new modules together plus vnet, acr and bastion.<br><br>The environment's private DNS zone is named from local.ase_dns_suffix,<br>composed from the environment name, rather than from the module's<br>dns_suffix output. Azure derives the suffix from the name, so composing<br>it keeps the value known at plan time, which is what the vnet module's<br>for_each over private_dns_zone_names requires. A computed attribute there<br>fails with "Invalid for_each argument". A check block asserts the<br>composed name matches the real suffix once applied.<br><br>Subnets are sized for a demo, not production: the ASE subnet is at the<br>documented /27 minimum, which leaves almost no room to scale out. The<br>README says so explicitly, alongside the cost and duration warnings.<br><br>The registry is created empty, so the README documents the az acr import<br>step needed before the app has anything to pull.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- fix(examples): declare nsg rule attributes and enable vnet image pull<br><br>spoke_vnet_subnets omitted nsg_inbound_rules and nsg_outbound_rules from<br>its object type. Terraform silently drops object attributes that are not<br>in the declared type, so the bastion SSH rule in dev.tfvars was discarded<br>with no error and apply reported no changes while no NSG existed. Declare<br>both, matching aca-simple.<br><br>The bastion's public IP is Standard SKU, which is closed to inbound by<br>default, so SSH needs an explicit allow rule to reach the VM.<br><br>Set vnet_image_pull_enabled on the app: the App Service Environment<br>refuses to have it disabled, and the ACR is only reachable privately.<br><br>Verified end to end: image imported with az acr import, pulled through<br>the private endpoint with the module identity, and served over the<br>internal load balancer. curl from the bastion returns HTTP 200.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- docs(examples): record why App Service needs a gateway to scale past one app<br><br>A private endpoint cannot target an App Service Environment. Azure<br>rejects it with "Private Link for ASE is invalid. If this is an ASEv3,<br>private endpoints can still be added to individual apps within the<br>ASEv3." An environment is made private with internal_load_balancing_mode<br>instead, which is the structural difference from acaenv: a Container Apps<br>environment is managed infrastructure outside the VNet, so it takes a<br>private endpoint, while an App Service Environment already sits inside<br>the subnet.<br><br>Two consequences are worth stating before someone reaches for the acaenv<br>pattern here. App Service has no environment-level router, so there is no<br>equivalent of http_route_configs for path matching, rewrites or weighted<br>targets across apps. And ingress stays per-app, so every app added is<br>another private endpoint.<br><br>A private Application Gateway or API Management in front of the<br>environment covers both: it supplies the routing rules and collapses<br>ingress to a single private entry point.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
- feat(examples): exercise key vault references and environment variables<br><br>webapp-simple had no Key Vault, so the module's key_vault_secrets feature<br>was only verified by construction. Add a vault behind a private endpoint,<br>a secret, and a reference to it from the app.<br><br>Also show the three ways a value reaches the container, since on App<br>Service they all arrive as environment variables and only differ in where<br>the value comes from: literal, wired from another resource, and resolved<br>from Key Vault at runtime.<br><br>AZURE_CLIENT_ID is load bearing rather than decorative. The app uses a<br>user assigned identity and DefaultAzureCredential reaches for the system<br>assigned one, so without it any SDK call from the app fails despite the<br>identity holding the right roles. It references the module's own output,<br>which is not a cycle because the identity does not depend on app_settings<br>-- the same pattern examples/todo-api/aca.tf already uses.<br><br>The vault allows public network access, which a real environment would<br>not. The keyvault module grants the caller Key Vault Administrator, a<br>data plane role, and Terraform runs outside the VNet, so writing the<br>secret needs the public endpoint. The app still reads through the private<br>endpoint because the private DNS zone is linked to the VNet.<br><br>Verified against Azure: the platform reports the reference as Resolved<br>against vault kv-webapp-simple-prev, and the app still serves HTTP 200.<br><br>Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>