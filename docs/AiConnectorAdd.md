# Akeyless::AiConnectorAdd

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ara_allowed_host** | **Array&lt;String&gt;** |  | [optional] |
| **ara_allowed_target** | **Array&lt;String&gt;** |  | [optional] |
| **ara_enabled** | **Boolean** | Enable or disable Agentic Runtime Authority rule enforcement for this item. When false, user-defined input/output rules are stored but not enforced; the base security validation still runs.  AraEnabled is tri-state (nil/true/false), not a plain bool: it self-encodes its wire value (see akl.OptionalBool) so an explicit false survives the curl-proxy relay instead of being dropped like a default-false bool flag. | [optional] |
| **ara_host_provider** | **String** |  | [optional] |
| **enable_agentic_runtime_authority** | **Boolean** | EnableAra is the documented spelling of AraEnabled. Both set the same field; --ara-enabled shipped first and stays as an undocumented alias so existing scripts and the Terraform provider keep working. | [optional] |
| **enable_ai_quorum** | **Boolean** | Turns on AI Quorum checks for this item. | [optional] |
| **input_rule** | **Array&lt;String&gt;** | Agentic input rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Sanitize input) | [optional] |
| **json** | **Boolean** | Set output format to JSON | [optional][default to false] |
| **name** | **String** | Name of the item to add as an AI connector |  |
| **output_rule** | **Array&lt;String&gt;** | Agentic output rule in name&#x3D;...,rule&#x3D;... format (e.g. name&#x3D;rule1,rule&#x3D;Mask secrets) | [optional] |
| **token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] |
| **uid_token** | **String** | The universal identity token, Required only for universal_identity authentication | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::AiConnectorAdd.new(
  ara_allowed_host: null,
  ara_allowed_target: null,
  ara_enabled: null,
  ara_host_provider: null,
  enable_agentic_runtime_authority: null,
  enable_ai_quorum: null,
  input_rule: null,
  json: null,
  name: null,
  output_rule: null,
  token: null,
  uid_token: null
)
```

