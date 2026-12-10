# Akeyless::TargetUpdateDB

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **azure_client_id** | **String** | (Optional) Client id (relevant for \&quot;cloud-service-provider\&quot; only) | [optional] |
| **azure_client_secret** | **String** | (Optional) Client secret (relevant for \&quot;cloud-service-provider\&quot; only) | [optional] |
| **azure_tenant_id** | **String** | (Optional) Tenant id (relevant for \&quot;cloud-service-provider\&quot; only) | [optional] |
| **client_certificate** | **String** | Client certificate for mutual TLS | [optional] |
| **client_key_passphrase** | **String** | Client private key passphrase for mutual TLS | [optional] |
| **client_private_key** | **String** | Client private key for mutual TLS | [optional] |
| **cloud_service_provider** | **String** | (Optional) Cloud service provider (currently only supports Azure) | [optional] |
| **cluster_mode** | **Boolean** | Cluster Mode | [optional] |
| **comment** | **String** | Deprecated - use description | [optional] |
| **connection_type** | **String** | Type of connection to mssql database [credentials/cloud-identity/wallet/parent-target] | [default to &#39;credentials&#39;] |
| **db_name** | **String** |  | [optional] |
| **db_server_certificates** | **String** | (Optional) DB server certificates | [optional] |
| **db_server_name** | **String** | (Optional) Server name for certificate verification | [optional] |
| **db_type** | **String** |  |  |
| **delete_protection** | **String** | Protection from accidental deletion of this object [true/false] | [optional] |
| **description** | **String** | Description of the object | [optional] |
| **enable_mtls** | **Boolean** | Enable mutual TLS | [optional] |
| **host** | **String** |  | [optional] |
| **json** | **Boolean** | Set output format to JSON | [optional][default to false] |
| **keep_prev_version** | **String** | Whether to keep previous version [true/false]. If not set, use default according to account settings | [optional] |
| **key** | **String** | The name of a key that used to encrypt the target secret value (if empty, the account default protectionKey key will be used) | [optional] |
| **lock_on_read** | **String** | Lock this secret after each successful value read | [optional] |
| **lock_ttl** | **String** | Lock TTL in minutes | [optional] |
| **max_versions** | **String** | Set the maximum number of versions, limited by the account settings defaults. | [optional] |
| **mongodb_atlas** | **Boolean** |  | [optional] |
| **mongodb_atlas_api_private_key** | **String** | MongoDB Atlas private key | [optional] |
| **mongodb_atlas_api_public_key** | **String** | MongoDB Atlas public key | [optional] |
| **mongodb_atlas_project_id** | **String** | MongoDB Atlas project ID | [optional] |
| **mongodb_default_auth_db** | **String** | MongoDB server default authentication database | [optional] |
| **mongodb_uri_options** | **String** | MongoDB server URI options | [optional] |
| **name** | **String** | Target name |  |
| **new_name** | **String** | New target name | [optional] |
| **oracle_failover_timeout** | **Integer** | Connection timeout per host in seconds, 1-60 (default 3). Requires --oracle-standby-host. | [optional] |
| **oracle_service_name** | **String** | Oracle db service name | [optional] |
| **oracle_standby_host** | **String** | Standby DB host. Setting it turns on Primary + Standby mode. On update, the standby flags replace the stored standby. | [optional] |
| **oracle_standby_port** | **String** |  | [optional][default to &#39;the primary port). Requires --oracle-standby-host.&#39;] |
| **oracle_standby_remove** | **Boolean** | Remove the standby and return the target to Single Host mode (update only). | [optional] |
| **oracle_standby_service** | **String** |  | [optional][default to &#39;--oracle-service-name). Requires --oracle-standby-host.&#39;] |
| **oracle_wallet_login_type** | **String** | Oracle Wallet login type (password/mtls) | [optional] |
| **oracle_wallet_p12_file_data** | **String** | Oracle wallet p12 file data in base64 | [optional] |
| **oracle_wallet_sso_file_data** | **String** | Oracle wallet sso file data in base64 | [optional] |
| **parent_target_name** | **String** | Name of the parent target, relevant only when connection-type is parent-target | [optional] |
| **port** | **String** |  | [optional] |
| **pwd** | **String** |  | [optional] |
| **rotate_on_unlock** | **String** | Rotate this secret after it is unlocked | [optional] |
| **skip_server_name_validation** | **String** | (Optional) Skip server name verification | [optional] |
| **snowflake_account** | **String** |  | [optional] |
| **snowflake_api_private_key** | **String** | RSA Private key (base64 encoded) | [optional] |
| **snowflake_api_private_key_password** | **String** | The Private key passphrase | [optional] |
| **ssl** | **Boolean** | Enable/Disable SSL [true/false] | [optional][default to false] |
| **ssl_certificate** | **String** | SSL connection certificate | [optional] |
| **token** | **String** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] |
| **uid_token** | **String** | The universal identity token, Required only for universal_identity authentication | [optional] |
| **user_name** | **String** |  | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::TargetUpdateDB.new(
  azure_client_id: null,
  azure_client_secret: null,
  azure_tenant_id: null,
  client_certificate: null,
  client_key_passphrase: null,
  client_private_key: null,
  cloud_service_provider: null,
  cluster_mode: null,
  comment: null,
  connection_type: null,
  db_name: null,
  db_server_certificates: null,
  db_server_name: null,
  db_type: null,
  delete_protection: null,
  description: null,
  enable_mtls: null,
  host: null,
  json: null,
  keep_prev_version: null,
  key: null,
  lock_on_read: null,
  lock_ttl: null,
  max_versions: null,
  mongodb_atlas: null,
  mongodb_atlas_api_private_key: null,
  mongodb_atlas_api_public_key: null,
  mongodb_atlas_project_id: null,
  mongodb_default_auth_db: null,
  mongodb_uri_options: null,
  name: null,
  new_name: null,
  oracle_failover_timeout: null,
  oracle_service_name: null,
  oracle_standby_host: null,
  oracle_standby_port: null,
  oracle_standby_remove: null,
  oracle_standby_service: null,
  oracle_wallet_login_type: null,
  oracle_wallet_p12_file_data: null,
  oracle_wallet_sso_file_data: null,
  parent_target_name: null,
  port: null,
  pwd: null,
  rotate_on_unlock: null,
  skip_server_name_validation: null,
  snowflake_account: null,
  snowflake_api_private_key: null,
  snowflake_api_private_key_password: null,
  ssl: null,
  ssl_certificate: null,
  token: null,
  uid_token: null,
  user_name: null
)
```

