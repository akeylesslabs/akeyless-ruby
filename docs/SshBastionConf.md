# Akeyless::SshBastionConf

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **allow_agent_forwarding** | **Boolean** | Allow SSH agent forwarding through the bastion, so a session can hop on to further hosts (default false) | [optional] |
| **allow_port_forwarding** | **Boolean** | Allow SSH port forwarding through the bastion (default false) | [optional] |
| **capture_keystrokes** | **Boolean** | Record every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts (default false) | [optional] |
| **capture_output** | **Boolean** | Include the target&#39;s terminal output in SSH session logs. When set to false, only executed commands are recorded (default true) | [optional] |
| **hide_session_recording** | **Boolean** |  | [optional] |
| **kexalgs** | **String** |  | [optional] |
| **log_forwarding** | [**LogForwardingConfigPart**](LogForwardingConfigPart.md) |  | [optional] |
| **mask_patterns** | **Array&lt;String&gt;** | Additional RE2 regular expressions for redacting values from SSH session logs | [optional] |
| **mask_secrets** | **Boolean** | Redact values that match known secret formats in SSH session logs, replacing them with [masked] (default true) | [optional] |
| **recording_locked** | **Array&lt;String&gt;** | Recording settings fixed by a bastion&#39;s deployment configuration, shown read only. Ignored on update | [optional] |
| **session_termination** | [**SshBastionSessionTermination**](SshBastionSessionTermination.md) |  | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::SshBastionConf.new(
  allow_agent_forwarding: null,
  allow_port_forwarding: null,
  capture_keystrokes: null,
  capture_output: null,
  hide_session_recording: null,
  kexalgs: null,
  log_forwarding: null,
  mask_patterns: null,
  mask_secrets: null,
  recording_locked: null,
  session_termination: null
)
```

