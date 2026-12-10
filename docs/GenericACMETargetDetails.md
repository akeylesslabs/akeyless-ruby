# Akeyless::GenericACMETargetDetails

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **account_key_pem** | **String** | ACME Account Private Key (PEM-encoded) Generated and stored by the gateway on first certificate issuance Stored encrypted, required for certificate operations and revocation | [optional] |
| **account_url** | **String** | ACME Account URL (returned after registration with the ACME server) Used to retrieve existing account instead of re-registering | [optional] |
| **acme_url** | **String** | ACME directory URL (https only) Required, cannot be updated | [optional] |
| **ca_certificate** | **String** | PEM CA certificate(s) used to verify the ACME server. When set, it replaces the system trust store Optional | [optional] |
| **challenge_type** | **String** | ACMEChallengeType defines ACME challenge type for Let&#39;s Encrypt | [optional] |
| **dns_propagation_wait** | **Integer** | A Duration represents the elapsed time between two instants as an int64 nanosecond count. The representation limits the largest representable duration to approximately 290 years. | [optional] |
| **dns_resolvers** | **Array&lt;String&gt;** | Custom recursive DNS resolvers (ip:port) for propagation checks. | [optional] |
| **dns_skip_precheck** | **Boolean** | Skip authoritative nameserver propagation pre-check. | [optional] |
| **dns_target_name** | **String** | Name of DNS target (transient field - not stored in DB) Used by CLI to pass DNS target name to SDK for creating target_object_assoc Retrieved from target_object_assoc when reading target Required when ChallengeType is \&quot;dns\&quot; | [optional] |
| **dns_target_type** | **String** |  | [optional] |
| **dns_timeout** | **Integer** | A Duration represents the elapsed time between two instants as an int64 nanosecond count. The representation limits the largest representable duration to approximately 290 years. | [optional] |
| **dns_zone** | **String** | Cloudflare zone identifier Required when DNSTargetType is Cloudflare | [optional] |
| **eab_hmac_key** | **String** | External Account Binding HMAC key (base64url) Required with challenge none until the ACME account is registered on first issuance Cleared once the gateway stores the ACME account | [optional] |
| **eab_key_id** | **String** | External Account Binding key identifier Required with challenge none until the ACME account is registered on first issuance Cleared once the gateway stores the ACME account | [optional] |
| **email** | **String** | Email address for ACME account registration Required | [optional] |
| **expected_account** | **String** | Request-only, never stored: the account fingerprint that these details were read with, set by a client that saves them whole from an earlier copy (the Console, through the Gateway). The SDK sends it to UAM as the ACMETargetExpectedAccountAttr attribute and removes it before the details are encrypted. Nil when the client did not read the details first; empty means no account was stored. | [optional] |
| **gcp_project** | **String** | GCP Cloud DNS: Project ID Optional - can be derived from service account | [optional] |
| **hosted_zone** | **String** | AWS Route53: Hosted zone ID Required when DNSTargetType is AWS | [optional] |
| **resource_group** | **String** | Azure DNS: Resource group name Required when DNSTargetType is Azure | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::GenericACMETargetDetails.new(
  account_key_pem: null,
  account_url: null,
  acme_url: null,
  ca_certificate: null,
  challenge_type: null,
  dns_propagation_wait: null,
  dns_resolvers: null,
  dns_skip_precheck: null,
  dns_target_name: null,
  dns_target_type: null,
  dns_timeout: null,
  dns_zone: null,
  eab_hmac_key: null,
  eab_key_id: null,
  email: null,
  expected_account: null,
  gcp_project: null,
  hosted_zone: null,
  resource_group: null
)
```

