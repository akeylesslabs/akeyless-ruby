# Akeyless::HashiVaultTargetDetails

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **custom_fields** | **Hash&lt;String, String&gt;** |  | [optional] |
| **vault_namespaces** | **String** |  | [optional] |
| **vault_token** | **String** |  | [optional] |
| **vault_url** | **String** |  | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::HashiVaultTargetDetails.new(
  custom_fields: null,
  vault_namespaces: null,
  vault_token: null,
  vault_url: null
)
```

