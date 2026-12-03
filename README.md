# slm-role-resource-self-description-service
Ansible role for setting up resource-self-description-service on target host


## SLM ansible_service contract

The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository): they target the inventory group `ssh`, take the platform information from `slm.platform`, the resource
certificate and private key from `slm_secrets.params.resource_certificate` / `resource_private_key` (issued by Resource
Management, `issueResourceCertificate`) and install nothing at job start (image
`ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service`). The root of the certificate chain (last certificate)
is trusted in the system and Java store. No access to Consul or Vault.

Optional variables: `aas_registry_url`, `submodel_registry_url` (default `https://<slm.platform.hostname>/aas/shell-registry`
and `/aas/submodel-registry`), `keycloak_url` (default `slm.platform.keycloakUrl`), `slm_ip` (adds `slm_ip slm_hostname` to `/etc/hosts`).
