# Akeyless::ARAAllowedHosts

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **host_provider_type** | **String** |  | [optional] |
| **hosts** | **Array&lt;String&gt;** |  | [optional] |
| **target_hosts** | [**Array&lt;TargetNameWithHosts&gt;**](TargetNameWithHosts.md) |  | [optional] |
| **target_ids** | **Array&lt;Integer&gt;** |  | [optional] |
| **targets** | **Array&lt;String&gt;** |  | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::ARAAllowedHosts.new(
  host_provider_type: null,
  hosts: null,
  target_hosts: null,
  target_ids: null,
  targets: null
)
```

