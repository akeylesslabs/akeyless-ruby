# Akeyless::ItemGeneralInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **agentic_rules** | [**AgenticRules**](AgenticRules.md) |  | [optional] |
| **ai_connector** | **Boolean** |  | [optional] |
| **cert_issue_details** | [**CertificateIssueInfo**](CertificateIssueInfo.md) |  | [optional] |
| **certificate_chain_info** | [**CertificateChainInfo**](CertificateChainInfo.md) |  | [optional] |
| **certificate_format** | **String** |  | [optional] |
| **certificates_template_info** | [**CertificateTemplateInfo**](CertificateTemplateInfo.md) |  | [optional] |
| **classic_key_details** | [**ClassicKeyDetailsInfo**](ClassicKeyDetailsInfo.md) |  | [optional] |
| **cluster_gw_url** | **String** |  | [optional] |
| **display_metadata** | **String** |  | [optional] |
| **dynamic_secret_producer_details** | [**DynamicSecretProducerInfo**](DynamicSecretProducerInfo.md) |  | [optional] |
| **expiration_events** | [**Array&lt;CertificateExpirationEvent&gt;**](CertificateExpirationEvent.md) |  | [optional] |
| **importer_info** | [**ImporterInfo**](ImporterInfo.md) |  | [optional] |
| **issuer_overview_info** | [**IssuerOverviewInfo**](IssuerOverviewInfo.md) |  | [optional] |
| **lock_on_read** | **Boolean** |  | [optional] |
| **lock_ttl** | **Integer** |  | [optional] |
| **next_rotation_events** | [**Array&lt;NextAutoRotationEvent&gt;**](NextAutoRotationEvent.md) |  | [optional] |
| **oidc_client_info** | [**OidcClientInfo**](OidcClientInfo.md) |  | [optional] |
| **password_policy** | [**PasswordPolicyInfo**](PasswordPolicyInfo.md) |  | [optional] |
| **pending_rotate_on_unlock** | **Boolean** |  | [optional] |
| **rotate_on_unlock** | **Boolean** |  | [optional] |
| **rotated_secret_details** | [**RotatedSecretDetailsInfo**](RotatedSecretDetailsInfo.md) |  | [optional] |
| **secure_remote_access_details** | [**SecureRemoteAccess**](SecureRemoteAccess.md) |  | [optional] |
| **static_secret_info** | [**StaticSecretDetailsInfo**](StaticSecretDetailsInfo.md) |  | [optional] |
| **tokenizer_info** | [**TokenizerInfo**](TokenizerInfo.md) |  | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::ItemGeneralInfo.new(
  agentic_rules: null,
  ai_connector: null,
  cert_issue_details: null,
  certificate_chain_info: null,
  certificate_format: null,
  certificates_template_info: null,
  classic_key_details: null,
  cluster_gw_url: null,
  display_metadata: null,
  dynamic_secret_producer_details: null,
  expiration_events: null,
  importer_info: null,
  issuer_overview_info: null,
  lock_on_read: null,
  lock_ttl: null,
  next_rotation_events: null,
  oidc_client_info: null,
  password_policy: null,
  pending_rotate_on_unlock: null,
  rotate_on_unlock: null,
  rotated_secret_details: null,
  secure_remote_access_details: null,
  static_secret_info: null,
  tokenizer_info: null
)
```

