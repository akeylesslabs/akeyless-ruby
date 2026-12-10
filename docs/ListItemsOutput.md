# Akeyless::ListItemsOutput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **has_next** | **Boolean** |  | [optional] |
| **items** | [**Array&lt;Item&gt;**](Item.md) |  | [optional] |
| **key_details_included** | **Boolean** | KeyDetailsIncluded is set when WithKeyDetails was asked for and served; a server without the option leaves it false. | [optional] |
| **key_details_partial** | **Boolean** | KeyDetailsPartial is set when the key details of some keys of this page could not be read: those keys are listed without them. | [optional] |
| **next_page** | **String** |  | [optional] |
| **protection_key_names_partial** | **Boolean** | ProtectionKeyNamesPartial is set when WithProtectionKeyName was asked for and the protection keys of some secrets of this page could not be read: those secrets are listed without the name. | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::ListItemsOutput.new(
  has_next: null,
  items: null,
  key_details_included: null,
  key_details_partial: null,
  next_page: null,
  protection_key_names_partial: null
)
```

