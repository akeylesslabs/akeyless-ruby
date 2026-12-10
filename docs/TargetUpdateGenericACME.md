# Akeyless::TargetUpdateGenericACME

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **acme_ca_certificate** | **String** | Base64-encoded PEM CA certificate(s) used to verify a private or self-hosted ACME server. When set, it replaces the system trust store | [optional] |
| **acme_challenge** | **String** | ACME challenge type. Options: [dns/http/none] | [optional] |
| **acme_url** | **String** | ACME directory URL (https). Cannot be updated: when given it must equal the stored value | [optional] |
| **delete_protection** | **String** | Protection from accidental deletion of this object [true/false] | [optional] |
| **description** | **String** | Description of the object | [optional] |
| **dns_propagation_wait** | **String** | Fixed wait after TXT publish (e.g. 30s, 2m). If omitted with pre-check on, no extra sleep (polling only). If omitted with --dns-skip-precheck, gateway uses 30s. DNS challenge only | [optional] |
| **dns_resolvers** | **Array&lt;String&gt;** | Custom DNS resolvers (ip:port) for DNS-01. Repeat for multiple. If omitted, Lego uses /etc/resolv.conf or Google Public DNS. DNS challenge only | [optional] |
| **dns_skip_precheck** | **Boolean** | Skip DNS TXT pre-check before CA validation. If --dns-propagation-wait is omitted and this flag is set, gateway waits 30s before CA validation. DNS challenge only | [optional] |
| **dns_target_creds** | **String** | Name of existing cloud target for DNS credentials. Required when challenge type is dns. Supported providers: AWS, Azure, GCP, Cloudflare, custom-dns | [optional] |
| **dns_timeout** | **String** | Per-query DNS lookup timeout during pre-check (e.g. 10s), not total poll time. If omitted with pre-check on, Lego library default applies (10s per query on Linux). Ignored when --dns-skip-precheck is set. DNS challenge only | [optional] |
| **dns_zone** | **String** | Cloudflare DNS zone identifier. Required when DNS credentials target is Cloudflare | [optional] |
| **eab_hmac_key** | **String** | External Account Binding HMAC key (base64url) | [optional] |
| **eab_key_id** | **String** | External Account Binding key identifier | [optional] |
| **email** | **String** | Email address for ACME account registration | [optional] |
| **gcp_project** | **String** | GCP Cloud DNS project ID. Optional and can be derived from service account | [optional] |
| **hosted_zone** | **String** | AWS Route53 hosted zone ID. Required when DNS credentials target is AWS | [optional] |
| **json** | **Boolean** | Set output format to JSON | [optional][default to false] |
| **keep_prev_version** | **String** | Whether to keep previous version [true/false]. If not set, use default according to account settings | [optional] |
| **key** | **String** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) | [optional] |
| **lock_on_read** | **String** | Lock this secret after each successful value read | [optional] |
| **lock_ttl** | **String** | Lock TTL in minutes | [optional] |
| **max_versions** | **String** | Set the maximum number of versions, limited by the account settings defaults. | [optional] |
| **name** | **String** | Target name |  |
| **new_name** | **String** | New target name | [optional] |
| **resource_group** | **String** | Azure resource group name. Required when DNS credentials target is Azure | [optional] |
| **rotate_on_unlock** | **String** | Rotate this secret after it is unlocked | [optional] |
| **token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] |
| **uid_token** | **String** | The universal identity token, Required only for universal_identity authentication | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::TargetUpdateGenericACME.new(
  acme_ca_certificate: null,
  acme_challenge: null,
  acme_url: null,
  delete_protection: null,
  description: null,
  dns_propagation_wait: null,
  dns_resolvers: null,
  dns_skip_precheck: null,
  dns_target_creds: null,
  dns_timeout: null,
  dns_zone: null,
  eab_hmac_key: null,
  eab_key_id: null,
  email: null,
  gcp_project: null,
  hosted_zone: null,
  json: null,
  keep_prev_version: null,
  key: null,
  lock_on_read: null,
  lock_ttl: null,
  max_versions: null,
  name: null,
  new_name: null,
  resource_group: null,
  rotate_on_unlock: null,
  token: null,
  uid_token: null
)
```

