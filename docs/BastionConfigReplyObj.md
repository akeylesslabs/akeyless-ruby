# Akeyless::BastionConfigReplyObj

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **cluster_id** | **String** |  | [optional] |
| **deployment_locked** | **Array&lt;String&gt;** | Remote Access settings that a bastion&#39;s deployment configuration fixes, as paths in this config, shown read only. Ignored on update | [optional] |
| **desktop_app** | [**SraDesktopAppConf**](SraDesktopAppConf.md) |  | [optional] |
| **gator_cluster_id** | **Integer** |  | [optional] |
| **global** | [**BastionGlobalConf**](BastionGlobalConf.md) |  | [optional] |
| **ssh_bastion** | [**SshBastionConf**](SshBastionConf.md) |  | [optional] |
| **web_bastion** | [**WebBastionConf**](WebBastionConf.md) |  | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::BastionConfigReplyObj.new(
  cluster_id: null,
  deployment_locked: null,
  desktop_app: null,
  gator_cluster_id: null,
  global: null,
  ssh_bastion: null,
  web_bastion: null
)
```

