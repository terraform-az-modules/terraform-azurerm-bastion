## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| bastion\_host\_sku | Bastion SKU: Basic, Standard, or Premium. | `string` | `"Basic"` | no |
| bastion\_log\_categories | Bastion diagnostic log categories. | `list(string)` | <pre>[<br>  "BastionAuditLogs"<br>]</pre> | no |
| bastion\_metric\_categories | Bastion diagnostic metric categories. | `list(string)` | <pre>[<br>  "AllMetrics"<br>]</pre> | no |
| create\_public\_ip | Create a public IP for Bastion. Must be false for private-only Premium deployment. | `bool` | `true` | no |
| ddos\_protection\_mode | Public IP DDoS protection mode. | `string` | `"VirtualNetworkInherited"` | no |
| ddos\_protection\_plan\_id | DDoS protection plan ID. | `string` | `null` | no |
| diagnostic\_setting\_enable | n/a | `bool` | `true` | no |
| domain\_name\_label | Public IP DNS label. | `string` | `null` | no |
| enable\_copy\_paste | Enable copy/paste for Bastion. | `bool` | `true` | no |
| enable\_file\_copy | Enable file copy for Bastion. Standard/Premium only. | `bool` | `false` | no |
| enable\_ip\_connect | Enable IP connect feature. | `bool` | `false` | no |
| enable\_kerberos | Enable Kerberos authentication. Standard/Premium only. | `bool` | `false` | no |
| enable\_public\_ip\_diagnostics | Enable diagnostics for the Bastion public IP resource. | `bool` | `true` | no |
| enable\_shareable\_link | Enable shareable link. Standard/Premium only. | `bool` | `false` | no |
| enable\_tunneling | Enable tunneling. Standard/Premium only. | `bool` | `false` | no |
| enabled | Set to false to prevent module creation. | `bool` | `true` | no |
| environment | Environment (e.g. prod, dev, staging). | `string` | `"app-test"` | no |
| eventhub\_authorization\_rule\_id | Event Hub authorization rule ID for diagnostics. | `string` | `null` | no |
| eventhub\_name | Event Hub name for diagnostics. | `string` | `null` | no |
| label\_order | Label order. | `list(string)` | <pre>[<br>  "name",<br>  "environment"<br>]</pre> | no |
| location | Azure location. | `string` | `"eastus"` | no |
| log\_analytics\_destination\_type | AzureDiagnostics or Dedicated. | `string` | `"AzureDiagnostics"` | no |
| log\_analytics\_workspace\_id | n/a | `string` | `null` | no |
| log\_enabled | Enable Bastion logs. | `bool` | `true` | no |
| managedby | ManagedBy tag value. | `string` | `"Az-Terraform Modules"` | no |
| metric\_enabled | Enable Bastion metrics. | `bool` | `true` | no |
| name | Name (e.g. app or cluster). | `string` | `"app"` | no |
| pip\_logs | n/a | <pre>object({<br>    enabled        = bool<br>    category       = optional(list(string))<br>    category_group = optional(list(string))<br>  })</pre> | <pre>{<br>  "category_group": [<br>    "AllLogs"<br>  ],<br>  "enabled": true<br>}</pre> | no |
| private\_only\_enabled | Deploy Bastion in private-only mode. Premium only. | `bool` | `false` | no |
| public\_ip\_allocation\_method | Public IP allocation method. | `string` | `"Static"` | no |
| public\_ip\_sku | Public IP SKU. | `string` | `"Standard"` | no |
| repository | Module repository. | `string` | `"https://github.com/terraform-az-modules/terraform-azurerm-bastion.git"` | no |
| resource\_group\_name | Resource group name. | `string` | `null` | no |
| scale\_units | Scale units for Standard SKU. | `number` | `2` | no |
| storage\_account\_id | Storage account ID for diagnostics. | `string` | `null` | no |
| subnet\_id | AzureBastionSubnet ID. | `string` | `null` | no |
| zone | Zone for the public IP. | `string` | `null` | no |

## Outputs

| Name | Description |
|------|-------------|
| dns\_name | DNS name of the Bastion host. |
| id | Resource ID of the Bastion host. |
| private\_only\_enabled | Whether Bastion is deployed in private-only mode. |
| public\_ip\_id | Resource ID of the Bastion public IP, if created. |

