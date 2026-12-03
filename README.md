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

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base` (pinned via
  `ARG BASE_IMAGE`) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:X.Y.Z`, the branch `main` builds
`:main`, pull requests only build. The capability definition (`capability.json`) references the image and the git
`ref` of the playbooks with the same tag, e.g. `ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:1.1.0` and `1.1.0`.
