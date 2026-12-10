# Akeyless::TargetUpdateWindows

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **certificate** | **String** | SSL CA certificate in base64 encoding generated from a trusted Certificate Authority (CA) | [optional] |
| **connection_type** | **String** | Type of connection to Windows Server [credentials/parent-target] | [optional][default to &#39;credentials&#39;] |
| **custom_field** | **Hash&lt;String, String&gt;** | Additional custom fields to associate with the item, to specify multiple fields repeat the argument: --custom-field fieldName1&#x3D;value1 -c fieldName2&#x3D;value2 | [optional] |
| **delete_protection** | **String** | Protection from accidental deletion of this object [true/false] | [optional] |
| **description** | **String** | Description of the object | [optional] |
| **domain** | **String** | User domain name | [optional] |
| **hostname** | **String** | Server hostname |  |
| **json** | **Boolean** | Set output format to JSON | [optional][default to false] |
| **keep_prev_version** | **String** | Whether to keep previous version [true/false]. If not set, use default according to account settings | [optional] |
| **key** | **String** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) | [optional] |
| **lock_on_read** | **String** | Lock this secret after each successful value read | [optional] |
| **lock_ttl** | **String** | Lock TTL in minutes | [optional] |
| **max_versions** | **String** | Set the maximum number of versions, limited by the account settings defaults. | [optional] |
| **name** | **String** | Target name |  |
| **new_name** | **String** | New target name | [optional] |
| **parent_target_name** | **String** | Name of the parent target, relevant only when connection-type is parent-target | [optional] |
| **password** | **String** | Privileged user password | [default to &#39;dummy_value&#39;] |
| **port** | **String** | Server WinRM port | [optional][default to &#39;5986&#39;] |
| **rotate_on_unlock** | **String** | Rotate this secret after it is unlocked | [optional] |
| **token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] |
| **uid_token** | **String** | The universal identity token, Required only for universal_identity authentication | [optional] |
| **use_tls** | **String** | Enable/Disable TLS for WinRM over HTTPS [true/false] | [optional][default to &#39;true&#39;] |
| **username** | **String** | Privileged username | [default to &#39;dummy_value&#39;] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::TargetUpdateWindows.new(
  certificate: null,
  connection_type: null,
  custom_field: null,
  delete_protection: null,
  description: null,
  domain: null,
  hostname: null,
  json: null,
  keep_prev_version: null,
  key: null,
  lock_on_read: null,
  lock_ttl: null,
  max_versions: null,
  name: null,
  new_name: null,
  parent_target_name: null,
  password: null,
  port: null,
  rotate_on_unlock: null,
  token: null,
  uid_token: null,
  use_tls: null,
  username: null
)
```

