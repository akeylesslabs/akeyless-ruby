# Akeyless::BastionGlobalConf

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **allowed_access_ids** | **Array&lt;String&gt;** | Access IDs allowed to open a Remote Access session. An empty list allows every caller that passes RBAC | [optional] |
| **allowed_bastion_urls** | **Array&lt;String&gt;** |  | [optional] |
| **allowed_ssh_url** | **String** |  | [optional] |
| **blocked_access_ids** | **Array&lt;String&gt;** | Access IDs refused a Remote Access session, even when allowed | [optional] |
| **default_session_ttl_minutes** | **Integer** |  | [optional] |
| **legacy_signing_alg** | **Boolean** |  | [optional] |
| **rdp_username_sub_claim** | **String** |  | [optional] |
| **ssh_username_sub_claim** | **String** |  | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::BastionGlobalConf.new(
  allowed_access_ids: null,
  allowed_bastion_urls: null,
  allowed_ssh_url: null,
  blocked_access_ids: null,
  default_session_ttl_minutes: null,
  legacy_signing_alg: null,
  rdp_username_sub_claim: null,
  ssh_username_sub_claim: null
)
```

