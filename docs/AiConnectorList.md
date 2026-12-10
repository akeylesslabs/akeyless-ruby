# Akeyless::AiConnectorList

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **auto_pagination** | **String** | Retrieve all items using pagination, when disabled retrieving only first 1000 items | [optional][default to &#39;enabled&#39;] |
| **filter** | **String** | Filter by item name or part of it | [optional] |
| **json** | **Boolean** | Set output format to JSON | [optional][default to false] |
| **pagination_token** | **String** | Next page reference | [optional] |
| **path** | **String** | Path to folder | [optional] |
| **tag** | **String** | Filter by item tag | [optional] |
| **token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] |
| **uid_token** | **String** | The universal identity token, Required only for universal_identity authentication | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::AiConnectorList.new(
  auto_pagination: null,
  filter: null,
  json: null,
  pagination_token: null,
  path: null,
  tag: null,
  token: null,
  uid_token: null
)
```

