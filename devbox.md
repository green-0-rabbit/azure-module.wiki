# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "devbox" {
  source = "git::ssh://git@github.com/green-0-rabbit/azure-module.git?ref=devbox/v1.0.0"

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
| [azurerm_bastion_host.devbox_bastion](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/bastion_host) | resource |
| [azurerm_managed_disk.devbox_data](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/managed_disk) | resource |
| [azurerm_network_interface.nic](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_interface) | resource |
| [azurerm_public_ip.pip](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/public_ip) | resource |
| [azurerm_virtual_machine_data_disk_attachment.devbox](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_data_disk_attachment) | resource |
| [azurerm_virtual_machine_extension.wsl_bootstrap](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine_extension) | resource |
| [azurerm_windows_virtual_machine.devbox](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/windows_virtual_machine) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_admin_password"></a> [admin\_password](#input\_admin\_password) | Local admin password. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | Azure region (e.g., westeurope). | `string` | n/a | yes |
| <a name="input_networking"></a> [networking](#input\_networking) | Networking configuration for the VM and optional Bastion host. | <pre>object({<br/>    subnet_id          = string<br/>    enable_public_ip   = optional(bool, false)<br/>    virtual_network_id = optional(string)<br/>  })</pre> | n/a | yes |
| <a name="input_project"></a> [project](#input\_project) | Project name for tagging resources. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group where the Windows DevBox VM and related resources (NIC/NSG/disks) will be created. | `string` | n/a | yes |
| <a name="input_admin_username"></a> [admin\_username](#input\_admin\_username) | Admin username for the VM. | `string` | `"devadmin"` | no |
| <a name="input_bastion_name"></a> [bastion\_name](#input\_bastion\_name) | Optional Bastion host name override. | `string` | `null` | no |
| <a name="input_custom_image_id"></a> [custom\_image\_id](#input\_custom\_image\_id) | Optional custom image ID to use instead of a marketplace image. | `string` | `null` | no |
| <a name="input_data_disk_size_gb"></a> [data\_disk\_size\_gb](#input\_data\_disk\_size\_gb) | Data disk size in GB. | `number` | `100` | no |
| <a name="input_data_disk_sku"></a> [data\_disk\_sku](#input\_data\_disk\_sku) | Data disk storage account type. | `string` | `"Standard_LRS"` | no |
| <a name="input_datadisk_name"></a> [datadisk\_name](#input\_datadisk\_name) | Optional data disk name (defaults to <vm\_name>-data when null). | `string` | `null` | no |
| <a name="input_enable_bastion_host"></a> [enable\_bastion\_host](#input\_enable\_bastion\_host) | Enable Azure Bastion host creation for the Windows DevBox. | `bool` | `true` | no |
| <a name="input_enable_managed_identity"></a> [enable\_managed\_identity](#input\_enable\_managed\_identity) | Enable system-assigned managed identity on the VM. | `bool` | `true` | no |
| <a name="input_enable_wsl_bootstrap"></a> [enable\_wsl\_bootstrap](#input\_enable\_wsl\_bootstrap) | Run first-boot bootstrap to install VS Code (machine), WSL Ubuntu, and base toolchain. | `bool` | `false` | no |
| <a name="input_image_offer"></a> [image\_offer](#input\_image\_offer) | Source image offer. | `string` | `"windows-11"` | no |
| <a name="input_image_publisher"></a> [image\_publisher](#input\_image\_publisher) | Source image publisher. | `string` | `"MicrosoftWindowsDesktop"` | no |
| <a name="input_image_sku"></a> [image\_sku](#input\_image\_sku) | Source image SKU (Windows 11 25H2 Pro). | `string` | `"win11-25h2-pro"` | no |
| <a name="input_nic_name"></a> [nic\_name](#input\_nic\_name) | Optional NIC name (defaults to <vm\_name>-nic when null). | `string` | `null` | no |
| <a name="input_os_disk_sku"></a> [os\_disk\_sku](#input\_os\_disk\_sku) | OS disk storage account type. | `string` | `"Standard_LRS"` | no |
| <a name="input_osdisk_name"></a> [osdisk\_name](#input\_osdisk\_name) | Optional OS disk name (defaults to <vm\_name>-osdisk when null). | `string` | `null` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | n/a | `map(string)` | `{}` | no |
| <a name="input_vm_name"></a> [vm\_name](#input\_vm\_name) | Name of the Windows DevBox VM. | `string` | `"vm-windevbox"` | no |
| <a name="input_vm_size"></a> [vm\_size](#input\_vm\_size) | VM size (defaults to Standard\_D2s\_v3). | `string` | `"Standard_D2s_v3"` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bastion_name"></a> [bastion\_name](#output\_bastion\_name) | Name of the Windows DevBox Bastion host. |
| <a name="output_bastion_public_ip"></a> [bastion\_public\_ip](#output\_bastion\_public\_ip) | Developer Bastion has no public IP. |
| <a name="output_principal_id"></a> [principal\_id](#output\_principal\_id) | n/a |
| <a name="output_private_ip"></a> [private\_ip](#output\_private\_ip) | Private IP of the Windows DevBox VM. |
| <a name="output_public_ip"></a> [public\_ip](#output\_public\_ip) | n/a |
| <a name="output_vm_id"></a> [vm\_id](#output\_vm\_id) | Resource ID of the Windows DevBox VM. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-02-13)

- :twisted_rightwards_arrows:**[PR #9](https://github.com/green-0-rabbit/azure-module/pull/9)** - feat: Add Windows 11 development VM module with WSL bootstrap and Azubastion
- feat: Add Windows 11 development VM module with WSL bootstrap and Azure Bastion support