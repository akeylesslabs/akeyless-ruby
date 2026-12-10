# Akeyless::OracleStandbyDetails

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **failover_timeout** | **Integer** | Connection timeout in seconds (1-60) applied to each host attempt, defaults to 3 when empty | [optional] |
| **host** | **String** | Standby DB hostname, required in Primary + Standby mode | [optional] |
| **port** | **String** | Standby DB port, defaults to the primary port when empty | [optional] |
| **service_name** | **String** | Standby service name, defaults to the primary service name when empty | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::OracleStandbyDetails.new(
  failover_timeout: null,
  host: null,
  port: null,
  service_name: null
)
```

