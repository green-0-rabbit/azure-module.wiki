# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "vnet" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=vnet/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.1.0 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.50.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.50.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_firewall.fw](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/firewall) | resource |
| [azurerm_firewall_application_rule_collection.fw_app](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/firewall_application_rule_collection) | resource |
| [azurerm_firewall_nat_rule_collection.fw](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/firewall_nat_rule_collection) | resource |
| [azurerm_firewall_network_rule_collection.fw](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/firewall_network_rule_collection) | resource |
| [azurerm_network_security_group.nsg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_security_group) | resource |
| [azurerm_private_dns_zone_virtual_network_link.dzvlink](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/private_dns_zone_virtual_network_link) | resource |
| [azurerm_public_ip.fw-pip](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/public_ip) | resource |
| [azurerm_route_table.rt_to_firewall](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/route_table) | resource |
| [azurerm_subnet.fw-snet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet) | resource |
| [azurerm_subnet.snet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet) | resource |
| [azurerm_subnet_network_security_group_association.nsg-assoc](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet_network_security_group_association) | resource |
| [azurerm_subnet_route_table_association.rtassoc](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/subnet_route_table_association) | resource |
| [azurerm_virtual_network.vnet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_network) | resource |
| [azurerm_virtual_network_peering.remote_vnet_to_vnet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_network_peering) | resource |
| [azurerm_virtual_network_peering.vnet_to_remote_vnet](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_network_peering) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_enable_peering"></a> [enable\_peering](#input\_enable\_peering) | Enable peering with remote virtual network | `bool` | `false` | no |
| <a name="input_firewall"></a> [firewall](#input\_firewall) | Configuration object for Azure Firewall | <pre>object({<br/>    sku_name              = optional(string, "AZFW_VNet")<br/>    sku_tier              = optional(string, "Standard")<br/>    subnet_address_prefix = optional(list(string), [])<br/>    private_ip_address    = optional(string)<br/>    service_endpoints = optional(list(string), [<br/>      "Microsoft.AzureActiveDirectory",<br/>      "Microsoft.AzureCosmosDB",<br/>      "Microsoft.EventHub",<br/>      "Microsoft.KeyVault",<br/>      "Microsoft.ServiceBus",<br/>      "Microsoft.Sql",<br/>      "Microsoft.Storage",<br/>    ])<br/>    firewall_application_rules = optional(list(object({<br/>      name             = string<br/>      action           = string<br/>      source_addresses = list(string)<br/>      target_fqdns     = list(string)<br/>      protocol = object({<br/>        type = string<br/>        port = string<br/>      })<br/>    })), [])<br/>    firewall_network_rules = optional(list(object({<br/>      name                  = string<br/>      action                = string<br/>      source_addresses      = list(string)<br/>      destination_ports     = list(string)<br/>      destination_addresses = list(string)<br/>      protocols             = list(string)<br/>    })), [])<br/>    firewall_nat_rules = optional(list(object({<br/>      name                  = string<br/>      action                = string<br/>      source_addresses      = list(string)<br/>      destination_ports     = list(string)<br/>      destination_addresses = list(string)<br/>      translated_port       = number<br/>      translated_address    = string<br/>      protocols             = list(string)<br/>    })), [])<br/>  })</pre> | `null` | no |
| <a name="input_firewall_private_ip_address"></a> [firewall\_private\_ip\_address](#input\_firewall\_private\_ip\_address) | The private IP of the hub virtual network firewall | `string` | `null` | no |
| <a name="input_is_hub"></a> [is\_hub](#input\_is\_hub) | Boolean to indicate if the vNet is a hub vNet. | `bool` | `false` | no |
| <a name="input_location"></a> [location](#input\_location) | The location/region to keep all your network resources. To get the list of all locations with table format from azure cli, run 'az account list-locations -o table' | `string` | `""` | no |
| <a name="input_private_dns_zone_names"></a> [private\_dns\_zone\_names](#input\_private\_dns\_zone\_names) | List of Private DNS Zone names to link to the VNet | `list(string)` | `[]` | no |
| <a name="input_private_dns_zone_resource_group_name"></a> [private\_dns\_zone\_resource\_group\_name](#input\_private\_dns\_zone\_resource\_group\_name) | The resource group name where the private DNS zones reside | `string` | `""` | no |
| <a name="input_remote_virtual_network_id"></a> [remote\_virtual\_network\_id](#input\_remote\_virtual\_network\_id) | The id of hub virutal network | `string` | `""` | no |
| <a name="input_remote_virtual_network_name"></a> [remote\_virtual\_network\_name](#input\_remote\_virtual\_network\_name) | The name of remote virtual network | `string` | `""` | no |
| <a name="input_remote_virtual_network_resource_group_name"></a> [remote\_virtual\_network\_resource\_group\_name](#input\_remote\_virtual\_network\_resource\_group\_name) | The resource group name of the remote virtual network | `string` | `""` | no |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | A container that holds related resources for an Azure solution | `string` | `""` | no |
| <a name="input_route_table_id"></a> [route\_table\_id](#input\_route\_table\_id) | The ID of the route table to associate with the subnet | `string` | `""` | no |
| <a name="input_subnets"></a> [subnets](#input\_subnets) | For each subnet, create an object that contain fields | <pre>map(object({<br/>    subnet_address_prefix                         = list(string)<br/>    service_endpoints                             = optional(list(string), [])<br/>    private_link_service_network_policies_enabled = optional(bool, true)<br/>    firewall_enabled                              = optional(bool, false)<br/>    delegation = optional(object({<br/>      name = optional(string)<br/>      service_delegation = optional(object({<br/>        name    = optional(string)<br/>        actions = optional(list(string))<br/>      }))<br/>    }))<br/><br/>    nsg_inbound_rules = optional(map(object({<br/>      priority                   = number<br/>      direction                  = optional(string, "Inbound")<br/>      access                     = optional(string, "Allow")<br/>      protocol                   = optional(string, "Tcp")<br/>      source_port_range          = optional(string, "*")<br/>      destination_port_range     = optional(string, "*")<br/>      destination_port_ranges    = optional(set(string), [])<br/>      source_address_prefix      = optional(string)<br/>      source_address_prefixes    = optional(set(string), [])<br/>      destination_address_prefix = optional(string)<br/>      description                = optional(string)<br/>    })), {})<br/><br/>    nsg_outbound_rules = optional(map(object({<br/>      priority                   = number<br/>      direction                  = optional(string, "Outbound")<br/>      access                     = optional(string, "Allow")<br/>      protocol                   = optional(string, "Tcp")<br/>      source_port_range          = optional(string, "*")<br/>      destination_port_range     = optional(string, "*")<br/>      destination_port_ranges    = optional(set(string), [])<br/>      source_address_prefix      = optional(string)<br/>      source_address_prefixes    = optional(set(string), [])<br/>      destination_address_prefix = optional(string)<br/>      description                = optional(string)<br/>    })), {})<br/>  }))</pre> | `{}` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | A map of tags to add to all resources | `map(string)` | `{}` | no |
| <a name="input_vnet_address_space"></a> [vnet\_address\_space](#input\_vnet\_address\_space) | The address space to be used for the Azure virtual network. | `set(string)` | <pre>[<br/>  "10.2.0.0/16"<br/>]</pre> | no |
| <a name="input_vnet_name"></a> [vnet\_name](#input\_vnet\_name) | The name of the virtual network. | `string` | `""` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_address_space"></a> [address\_space](#output\_address\_space) | The address space of the newly created vNet |
| <a name="output_firewall_name"></a> [firewall\_name](#output\_firewall\_name) | The name of the Azure Firewall |
| <a name="output_firewall_private_ip"></a> [firewall\_private\_ip](#output\_firewall\_private\_ip) | The private IP of the Azure Firewall |
| <a name="output_firewall_public_ip"></a> [firewall\_public\_ip](#output\_firewall\_public\_ip) | The public IP of the Azure Firewall |
| <a name="output_id"></a> [id](#output\_id) | The id of the newly created vNet |
| <a name="output_location"></a> [location](#output\_location) | The location of the newly created vNet |
| <a name="output_name"></a> [name](#output\_name) | The Name of the newly created vNet |
| <a name="output_route_table_id"></a> [route\_table\_id](#output\_route\_table\_id) | The ID of the route table |
| <a name="output_subnet_ids"></a> [subnet\_ids](#output\_subnet\_ids) | The ids of subnets created inside the newly created vNet |
| <a name="output_subnet_prefixes"></a> [subnet\_prefixes](#output\_subnet\_prefixes) | The address prefixes of subnets created inside the newly created vNet |
| <a name="output_vnet_subnets_name_id"></a> [vnet\_subnets\_name\_id](#output\_vnet\_subnets\_name\_id) | Can be used to output map of subnet names and their IDs |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-02-12)

- :twisted_rightwards_arrows:**[PR #6](https://github.com/green-0-rabbit/azure-module/pull/6)** - feat: Add VNET module with subnet, NSG, and firewall configurations