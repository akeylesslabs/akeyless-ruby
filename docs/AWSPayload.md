# Akeyless::AWSPayload

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **aws_target_id** | **Integer** |  | [optional] |
| **key** | **String** |  | [optional] |
| **region** | **String** |  | [optional] |
| **secret** | **String** |  | [optional] |
| **session_token** | **String** | SessionToken is filled only at run time, from the target; a request that sets it is refused | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::AWSPayload.new(
  aws_target_id: null,
  key: null,
  region: null,
  secret: null,
  session_token: null
)
```

