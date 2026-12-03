# SLM Self Description Service capability (ansible-role-resource-self-description-service)

Base configuration capability of [Eclipse SLM](https://github.com/eclipse-slm/slm): sets up the
[resource-self-description-service](https://github.com/eclipse-slm/resource-self-description-service) on a resource.
The service provides a self-description of the resource as Asset Administration Shell, using the AAS and submodel
registries of the SLM.

## Description

The playbooks use the role `setup` of this repository. On the target host (Debian-based Linux with systemd, architecture
`x86_64`, `aarch64` or `arm64`, `become` required) **install** (`install.yml`)

* creates the user `slm` (member of the group `docker`, if it exists),
* removes OpenJDK packages older than 21 and installs Eclipse Temurin 21 JDK from the Adoptium apt repository,
* downloads `resource-self-description-service-0.0.1-SNAPSHOT.jar` from the GitHub releases to
  `/opt/slm/resource-self-description-service`,
* stores the resource certificate and private key in `/opt/slm/resource-self-description-service/certs` and trusts the
  root of the certificate chain (the last certificate) in the system CA store and the Java `cacerts` keystore,
* optionally adds `<slm_ip> <slm_hostname>` to `/etc/hosts`,
* opens TCP port `48048` with iptables and starts the systemd service `resource-self-description-service` (HTTPS on
  port 48048, JWT issuer `<keycloak_url>/realms/fabos`, Docker as data source).

**Uninstall** (`uninstall.yml`) stops and removes the service, the firewall rule, the installation directory and the
user `slm`, and removes `/etc/hosts` entries of former SLM versions (`consul`, `keycloak`, `aas-registry`, ...).

| Action | Playbook | Connection | Parameters |
|---|---|---|---|
| `INSTALL` | `install.yml` | `ssh` | see below; the action sets `issueResourceCertificate` |
| `UNINSTALL` | `uninstall.yml` | `ssh` | none |

Variables read by `install.yml`:

| Variable | Required | Meaning |
|---|---|---|
| `slm.resource_ids` | yes | exactly one resource id (the id of the resource in the SLM) |
| `slm.platform.hostname` | yes, unless `aas_registry_url`, `submodel_registry_url` and `slm_hostname` are set | hostname of the SLM |
| `slm.platform.keycloakUrl` | yes, unless `keycloak_url` is set | URL of the SLM Keycloak |
| `slm_secrets.params.resource_certificate` | yes | certificate of the resource (PEM, with chain; the last certificate is the root CA) |
| `slm_secrets.params.resource_private_key` | yes | private key of the certificate (PEM) |
| `aas_registry_url` | no | default `https://<slm.platform.hostname>/aas/shell-registry` |
| `submodel_registry_url` | no | default `https://<slm.platform.hostname>/aas/submodel-registry` |
| `keycloak_url` | no | default `slm.platform.keycloakUrl` |
| `slm_hostname`, `slm_ip` | no | with `slm_ip`, `<slm_ip> <slm_hostname>` is added to `/etc/hosts` |

The playbooks target the inventory group `ssh` and return no results. They do not access Consul or Vault.

## Usage with Eclipse SLM

The capability is defined by `capability.json` in this repository. Import it in the SLM UI under *Resource Management →
Capabilities → Import* with the repository URL
`https://github.com/eclipse-slm/ansible-role-resource-self-description-service` and a tag (e.g. `1.1.0`); it is also
part of the default capabilities the SLM imports at startup. The SLM takes the git `ref` of the playbooks from the
imported tag and replaces `${capability.version}` in the image name with it, so the playbooks of tag `1.1.0` run in
`ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:1.1.0`. Because of `issueResourceCertificate`,
Resource Management issues the resource certificate and passes it with the platform information to the job.

## Usage without Eclipse SLM

The playbooks are plain Ansible playbooks. Put the target host into the group `ssh`:

```yaml
# inventory.yml
all:
  children:
    ssh:
      hosts:
        device1:
          ansible_host: 192.168.0.10
          ansible_user: admin
          # ansible_become_password: ...   (or run ansible-playbook with -K)
```

Extra vars for `install.yml` (`uninstall.yml` needs none):

```yaml
# vars.yml
slm:
  resource_ids: ["6f1c2d1e-1234-4c3b-9a55-0b9a3e7c1f00"]
  platform:
    hostname: slm.example.com
    keycloakUrl: https://slm.example.com/keycloak
slm_secrets:
  params:
    resource_certificate: |
      -----BEGIN CERTIFICATE-----
      ... certificate of the resource, followed by the chain up to the root CA ...
      -----END CERTIFICATE-----
    resource_private_key: |
      -----BEGIN PRIVATE KEY-----
      ...
      -----END PRIVATE KEY-----
```

Get the collection in one of two ways:

1. Install it locally and run the playbooks:
   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   ansible-playbook -i inventory.yml install.yml -e @vars.yml
   ```
2. Run inside the execution environment image of the capability, which already contains it:
   ```bash
   docker run --rm -v "$PWD:/runner/project" -w /runner/project \
     -v ~/.ssh:/home/runner/.ssh:ro \
     ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:1.1.0 \
     ansible-playbook -i inventory.yml install.yml -e @vars.yml
   ```
   The image runs as user `1000:0` with home `/home/runner`; the mounted SSH key must be readable by uid 1000.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base:1.0.0` (pinned via
  `ARG BASE_IMAGE`; the base image is versioned independently of the SLM) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:X.Y.Z`,
the branch `main` builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:${capability.version}`, i.e. with the tag the
capability is imported from.

## Compatibility

| SLM version | capability version | playbook contract | notes |
|---|---|---|---|
| 1.3.0 | – | – | not shipped |
| 1.4.0 | 1.0.0 | – | executed by AWX |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service` |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
capabilities at import.

## License

Apache License 2.0, see [LICENSE](LICENSE).
