# Akeyless::GatewayUpdateRemoteAccess

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **allow_agent_forwarding** | **String** | Allow SSH agent forwarding through the bastion, so a session can hop on to further hosts [true/false] | [optional] |
| **allow_port_forwarding** | **String** | Allow SSH port forwarding through the bastion [true/false] | [optional] |
| **allowed_access_ids** | **Array&lt;String&gt;** | Access ID allowed to open Remote Access sessions. Repeat the flag to list several. When the list is not empty, only the listed access IDs can connect. Pass an empty value to clear the list | [optional] |
| **allowed_ssh_url** | **String** | Specify a valid SSH-URL to tunnel to SSH session | [optional][default to &#39;use-existing&#39;] |
| **allowed_urls** | **String** | List of valid URLs to redirect from the Portal back to the remote access server (in a comma-delimited list) | [optional][default to &#39;use-existing&#39;] |
| **blocked_access_ids** | **Array&lt;String&gt;** | Access ID refused Remote Access sessions, even when allowed. Repeat the flag to list several. Pass an empty value to clear the list | [optional] |
| **capture_keystrokes** | **String** | Record every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts [true/false] | [optional] |
| **capture_output** | **String** | Include the target&#39;s terminal output in SSH session logs. When set to false, only executed commands are recorded [true/false] | [optional] |
| **default_session_ttl_minutes** | **String** | Default session TTL in minutes | [optional][default to &#39;use-existing&#39;] |
| **hide_session_recording** | **String** | Specifies whether to show/hide if the session is currently recorded [true/false] | [optional] |
| **json** | **Boolean** | Set output format to JSON | [optional][default to false] |
| **kexalgs** | **String** | Decide which algorithm will be used as part of the SSH initial hand-shake process | [optional][default to &#39;use-existing&#39;] |
| **keyboard_layout** | **String** | Enable support for additional keyboard layouts | [optional][default to &#39;use-existing&#39;] |
| **legacy_ssh_algorithm** | **String** | Signs SSH certificates using legacy ssh-rsa-cert-01@openssh.com signing algorithm [true/false] | [optional] |
| **mask_patterns** | **Array&lt;String&gt;** | An additional RE2 regular expression for redacting values from SSH session logs. Repeat the flag to add more patterns, or pass an empty value to remove all custom patterns | [optional] |
| **mask_secrets** | **String** | Redact values that match known secret formats in SSH session logs, replacing them with [masked] [true/false] | [optional] |
| **rdp_target_configuration** | **String** | Specify the usernameSubClaim that exists inside the IDP JWT, e.g. email | [optional][default to &#39;use-existing&#39;] |
| **ssh_target_configuration** | **String** | Specify the usernameSubClaim that exists inside the IDP JWT, e.g. email | [optional][default to &#39;use-existing&#39;] |
| **token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] |
| **uid_token** | **String** | The universal identity token, Required only for universal_identity authentication | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::GatewayUpdateRemoteAccess.new(
  allow_agent_forwarding: null,
  allow_port_forwarding: null,
  allowed_access_ids: null,
  allowed_ssh_url: null,
  allowed_urls: null,
  blocked_access_ids: null,
  capture_keystrokes: null,
  capture_output: null,
  default_session_ttl_minutes: null,
  hide_session_recording: null,
  json: null,
  kexalgs: null,
  keyboard_layout: null,
  legacy_ssh_algorithm: null,
  mask_patterns: null,
  mask_secrets: null,
  rdp_target_configuration: null,
  ssh_target_configuration: null,
  token: null,
  uid_token: null
)
```

