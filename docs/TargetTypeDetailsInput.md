# Akeyless::TargetTypeDetailsInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **aerospike_target_details** | [**AerospikeTargetDetails**](AerospikeTargetDetails.md) |  | [optional] |
| **alicloud_target_details** | [**AliCloudTargetDetails**](AliCloudTargetDetails.md) |  | [optional] |
| **anthropic_target_details** | [**AnthropicTargetDetails**](AnthropicTargetDetails.md) |  | [optional] |
| **artifactory_target_details** | [**ArtifactoryTargetDetails**](ArtifactoryTargetDetails.md) |  | [optional] |
| **atlassian_target_details** | [**AtlassianTargetDetails**](AtlassianTargetDetails.md) |  | [optional] |
| **aws_target_details** | [**AWSTargetDetails**](AWSTargetDetails.md) |  | [optional] |
| **azure_target_details** | [**AzureTargetDetails**](AzureTargetDetails.md) |  | [optional] |
| **bedrock_target_details** | [**BedrockTargetDetails**](BedrockTargetDetails.md) |  | [optional] |
| **chef_target_details** | [**ChefTargetDetails**](ChefTargetDetails.md) |  | [optional] |
| **cloudflare_target_details** | [**CloudflareTargetDetails**](CloudflareTargetDetails.md) |  | [optional] |
| **custom_dns_target_details** | [**CustomDnsTargetDetails**](CustomDnsTargetDetails.md) |  | [optional] |
| **custom_llm_target_details** | [**CustomLLMTargetDetails**](CustomLLMTargetDetails.md) |  | [optional] |
| **custom_target_details** | [**CustomTargetDetails**](CustomTargetDetails.md) |  | [optional] |
| **db_target_details** | [**DbTargetDetails**](DbTargetDetails.md) |  | [optional] |
| **digicert_target_details** | [**DigiCertTargetDetails**](DigiCertTargetDetails.md) |  | [optional] |
| **dockerhub_target_details** | [**DockerhubTargetDetails**](DockerhubTargetDetails.md) |  | [optional] |
| **eks_target_details** | [**EKSTargetDetails**](EKSTargetDetails.md) |  | [optional] |
| **f5_big_ip_target_details** | [**F5BigIpTargetDetails**](F5BigIpTargetDetails.md) |  | [optional] |
| **gcp_target_details** | [**GcpTargetDetails**](GcpTargetDetails.md) |  | [optional] |
| **gemini_target_details** | [**GeminiTargetDetails**](GeminiTargetDetails.md) |  | [optional] |
| **generic_acme_target_details** | [**GenericACMETargetDetails**](GenericACMETargetDetails.md) |  | [optional] |
| **github_target_details** | [**GithubTargetDetails**](GithubTargetDetails.md) |  | [optional] |
| **gitlab_target_details** | [**GitlabTargetDetails**](GitlabTargetDetails.md) |  | [optional] |
| **gke_target_details** | [**GKETargetDetails**](GKETargetDetails.md) |  | [optional] |
| **globalsign_atlas_target_details** | [**GlobalSignAtlasTargetDetails**](GlobalSignAtlasTargetDetails.md) |  | [optional] |
| **globalsign_target_details** | [**GlobalSignGCCTargetDetails**](GlobalSignGCCTargetDetails.md) |  | [optional] |
| **godaddy_target_details** | [**GodaddyTargetDetails**](GodaddyTargetDetails.md) |  | [optional] |
| **google_trust_target_details** | [**GoogleTrustTargetDetails**](GoogleTrustTargetDetails.md) |  | [optional] |
| **grok_target_details** | [**GrokTargetDetails**](GrokTargetDetails.md) |  | [optional] |
| **hashi_vault_target_details** | [**HashiVaultTargetDetails**](HashiVaultTargetDetails.md) |  | [optional] |
| **keycloak_target_details** | [**KeycloakTargetDetails**](KeycloakTargetDetails.md) |  | [optional] |
| **ldap_target_details** | [**LdapTargetDetails**](LdapTargetDetails.md) |  | [optional] |
| **letsencrypt_target_details** | [**LetsEncryptTargetDetails**](LetsEncryptTargetDetails.md) |  | [optional] |
| **linked_target_details** | [**LinkedTargetDetails**](LinkedTargetDetails.md) |  | [optional] |
| **mongo_db_target_details** | [**MongoDBTargetDetails**](MongoDBTargetDetails.md) |  | [optional] |
| **native_k8s_target_details** | [**NativeK8sTargetDetails**](NativeK8sTargetDetails.md) |  | [optional] |
| **okta_target_details** | [**OktaTargetDetails**](OktaTargetDetails.md) |  | [optional] |
| **openai_target_details** | [**OpenAITargetDetails**](OpenAITargetDetails.md) |  | [optional] |
| **ping_target_details** | [**PingTargetDetails**](PingTargetDetails.md) |  | [optional] |
| **rabbit_mq_target_details** | [**RabbitMQTargetDetails**](RabbitMQTargetDetails.md) |  | [optional] |
| **salesforce_target_details** | [**SalesforceTargetDetails**](SalesforceTargetDetails.md) |  | [optional] |
| **sectigo_target_details** | [**SectigoTargetDetails**](SectigoTargetDetails.md) |  | [optional] |
| **splunk_target_details** | [**SplunkTargetDetails**](SplunkTargetDetails.md) |  | [optional] |
| **ssh_target_details** | [**SSHTargetDetails**](SSHTargetDetails.md) |  | [optional] |
| **venafi_target_details** | [**VenafiTargetDetails**](VenafiTargetDetails.md) |  | [optional] |
| **web_target_details** | [**WebTargetDetails**](WebTargetDetails.md) |  | [optional] |
| **windows_target_details** | [**WindowsTargetDetails**](WindowsTargetDetails.md) |  | [optional] |
| **zerossl_target_details** | [**ZeroSSLTargetDetails**](ZeroSSLTargetDetails.md) |  | [optional] |

## Example

```ruby
require 'akeyless'

instance = Akeyless::TargetTypeDetailsInput.new(
  aerospike_target_details: null,
  alicloud_target_details: null,
  anthropic_target_details: null,
  artifactory_target_details: null,
  atlassian_target_details: null,
  aws_target_details: null,
  azure_target_details: null,
  bedrock_target_details: null,
  chef_target_details: null,
  cloudflare_target_details: null,
  custom_dns_target_details: null,
  custom_llm_target_details: null,
  custom_target_details: null,
  db_target_details: null,
  digicert_target_details: null,
  dockerhub_target_details: null,
  eks_target_details: null,
  f5_big_ip_target_details: null,
  gcp_target_details: null,
  gemini_target_details: null,
  generic_acme_target_details: null,
  github_target_details: null,
  gitlab_target_details: null,
  gke_target_details: null,
  globalsign_atlas_target_details: null,
  globalsign_target_details: null,
  godaddy_target_details: null,
  google_trust_target_details: null,
  grok_target_details: null,
  hashi_vault_target_details: null,
  keycloak_target_details: null,
  ldap_target_details: null,
  letsencrypt_target_details: null,
  linked_target_details: null,
  mongo_db_target_details: null,
  native_k8s_target_details: null,
  okta_target_details: null,
  openai_target_details: null,
  ping_target_details: null,
  rabbit_mq_target_details: null,
  salesforce_target_details: null,
  sectigo_target_details: null,
  splunk_target_details: null,
  ssh_target_details: null,
  venafi_target_details: null,
  web_target_details: null,
  windows_target_details: null,
  zerossl_target_details: null
)
```

