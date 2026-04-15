# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "bastion" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=bastion/v1.0.0"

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
| [azurerm_bastion_host.bastion](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/bastion_host) | resource |
| [azurerm_linux_virtual_machine.bastion](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/linux_virtual_machine) | resource |
| [azurerm_managed_disk.bastion_data](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/managed_disk) | resource |
| [azurerm_network_interface.bastion](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_interface) | resource |
| [azurerm_public_ip.bastion_pip](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/public_ip) | resource |
| [azurerm_virtual_machine_data_disk_attachment.bastion](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_data_disk_attachment) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_admin_password"></a> [admin\_password](#input\_admin\_password) | Local admin password (used with Azure Bastion). | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region (e.g., westeurope). | `string` | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Project name for tagging resources. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group where the Bastion VM and related resources (NIC/NSG/disks) will be created. | `string` | n/a | yes |
| <a name="input_subnet_id"></a> [subnet\_id](#input\_subnet\_id) | Subnet ID where the Bastion VM NIC will be attached. | `string` | n/a | yes |
| <a name="input_vnet_id"></a> [vnet\_id](#input\_vnet\_id) | n/a | `string` | n/a | yes |
| <a name="input_admin_username"></a> [admin\_username](#input\_admin\_username) | Admin username for the VM. | `string` | `"azureuser"` | no |
| <a name="input_data_disk_size_gb"></a> [data\_disk\_size\_gb](#input\_data\_disk\_size\_gb) | Data disk size in GB for Bastion blob storage. | `number` | `100` | no |
| <a name="input_data_disk_sku"></a> [data\_disk\_sku](#input\_data\_disk\_sku) | Data disk storage account type. | `string` | `"Standard_LRS"` | no |
| <a name="input_datadisk_name"></a> [datadisk\_name](#input\_datadisk\_name) | Optional data disk name (defaults to <vm\_name>-data when null). | `string` | `null` | no |
| <a name="input_enable_bastion_host"></a> [enable\_bastion\_host](#input\_enable\_bastion\_host) | Enable Azure Bastion host creation. | `bool` | `true` | no |
| <a name="input_enable_managed_identity"></a> [enable\_managed\_identity](#input\_enable\_managed\_identity) | Enable system-assigned managed identity on the Bastion VM. | `bool` | `true` | no |
| <a name="input_enable_public_ip"></a> [enable\_public\_ip](#input\_enable\_public\_ip) | n/a | `bool` | `false` | no |
| <a name="input_image_offer"></a> [image\_offer](#input\_image\_offer) | Source image offer (Ubuntu Jammy). | `string` | `"0001-com-ubuntu-server-jammy"` | no |
| <a name="input_image_publisher"></a> [image\_publisher](#input\_image\_publisher) | Source image publisher. | `string` | `"Canonical"` | no |
| <a name="input_image_sku"></a> [image\_sku](#input\_image\_sku) | Source image SKU (Ubuntu 22.04 LTS). | `string` | `"22_04-lts"` | no |
| <a name="input_nic_name"></a> [nic\_name](#input\_nic\_name) | Optional NIC name (defaults to <vm\_name>-nic when null). | `string` | `null` | no |
| <a name="input_os_disk_sku"></a> [os\_disk\_sku](#input\_os\_disk\_sku) | OS disk storage account type. | `string` | `"Standard_LRS"` | no |
| <a name="input_osdisk_name"></a> [osdisk\_name](#input\_osdisk\_name) | Optional OS disk name (defaults to <vm\_name>-osdisk when null). | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | n/a | `map(string)` | `{}` | no |
| <a name="input_vm_name"></a> [vm\_name](#input\_vm\_name) | Name of the Bastion VM. | `string` | `"vm-bastion"` | no |
| <a name="input_vm_size"></a> [vm\_size](#input\_vm\_size) | VM size for Bastion (POC-friendly default). | `string` | `"Standard_B2s"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bastion_private_ip"></a> [bastion\_private\_ip](#output\_bastion\_private\_ip) | Private IP of the Bastion VM. |
| <a name="output_bastion_vm_id"></a> [bastion\_vm\_id](#output\_bastion\_vm\_id) | Resource ID of the Bastion VM. |
| <a name="output_principal_id"></a> [principal\_id](#output\_principal\_id) | n/a |
| <a name="output_vm_public_ip"></a> [vm\_public\_ip](#output\_vm\_public\_ip) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-04-15)

- :twisted_rightwards_arrows:**[PR #17](https://github.com/green-0-rabbit/azure-module/pull/17)** - feat(bastion): Add Azure Bastion VM and related resources with configuration instructions