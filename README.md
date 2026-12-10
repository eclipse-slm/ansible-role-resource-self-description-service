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
* downloads `resource-self-description-service-0.1.0.jar` from the GitHub releases to
  `/opt/slm/resource-self-description-service`,
* stores the resource certificate and private key in `/opt/slm/resource-self-description-service/certs` and trusts the
  root of the certificate chain (the last certificate) in the system CA store and the Java `cacerts` keystore,
* writes the AAS authentication settings of the service (`AAS_AUTH_ENABLED=true`, `AAS_AUTH_TOKENURI`,
  `AAS_AUTH_CLIENTID`, `AAS_AUTH_CLIENTSECRET`) to the systemd `EnvironmentFile`
  `/etc/default/resource-self-description-service` (owner `root`, mode `0600`; the secret is never on the command line
  and the tasks handling it use `no_log`): the AAS and submodel registries are only reachable through Traefik with a
  Keycloak token, which the service fetches with the client credentials of the resource,
* optionally adds `<slm_ip> <slm_hostname>` to `/etc/hosts`,
* opens TCP port `48048` (`resource_self_description_service_port`) with iptables and starts the systemd service
  `resource-self-description-service` (HTTPS on that port, JWT issuer `<keycloak_url>/realms/fabos`, Docker as data source;
  restarted if the unit or its environment file changed).

**Uninstall** (`uninstall.yml`) stops and removes the service, its environment file, the firewall rule, the
installation directory and the user `slm`, and removes `/etc/hosts` entries of former SLM versions (`consul`, `keycloak`, `aas-registry`, ...).

| Action | Playbook | Connection | Parameters |
|---|---|---|---|
| `INSTALL` | `install.yml` | `ssh` | see below; the action sets `issueResourceCertificate` and `issueResourceClientCredentials` |
| `UNINSTALL` | `uninstall.yml` | `ssh` | none |

Variables read by `install.yml`:

| Variable | Required | Meaning |
|---|---|---|
| `slm.resource_ids` | yes | exactly one resource id (the id of the resource in the SLM) |
| `slm.platform.hostname` | yes, unless `aas_registry_url`, `submodel_registry_url` and `slm_hostname` are set | hostname of the SLM |
| `slm.platform.keycloakUrl` | yes, unless `keycloak_url` is set | URL of the SLM Keycloak |
| `slm_secrets.params.resource_certificate` | yes | certificate of the resource (PEM, with chain; the last certificate is the root CA) |
| `slm_secrets.params.resource_private_key` | yes | private key of the certificate (PEM) |
| `slm_secrets.params.resource_client_id` | yes, unless `resource_client_id` is set | id of the Keycloak client of the resource (realm `fabos`), created by Resource Management |
| `slm_secrets.params.resource_client_secret` | yes, unless `resource_client_secret` is set | secret of that client |
| `aas_registry_url` | no | default `https://<slm.platform.hostname>/aas/shell-registry` |
| `submodel_registry_url` | no | default `https://<slm.platform.hostname>/aas/submodel-registry` |
| `keycloak_url` | no | default `slm.platform.keycloakUrl` |
| `resource_client_id`, `resource_client_secret` | no | override `slm_secrets.params.resource_client_id` / `resource_client_secret` |
| `aas_auth_token_uri` | no | token endpoint, default `<keycloak_url>/realms/fabos/protocol/openid-connect/token` |
| `slm_hostname`, `slm_ip` | no | with `slm_ip`, `<slm_ip> <slm_hostname>` is added to `/etc/hosts` |
| `resource_self_description_service_port` | no | TCP port of the service and of its iptables rule, default `48048` |
| `port` | no | **deprecated**, former name of `resource_self_description_service_port` (`port` is a name ansible-core reserves and warns about); still used as fallback if `resource_self_description_service_port` is not set, will be removed in a future major version |

The playbooks target the inventory group `ssh` and return no results. They do not access Consul or Vault.

## Usage with Eclipse SLM

The capability is defined by `capability.json` in this repository. Import it in the SLM UI under *Resource Management →
Capabilities → Import* with the repository URL
`https://github.com/eclipse-slm/ansible-role-resource-self-description-service` and a tag (e.g. `1.1.0`); it is also
part of the default capabilities the SLM imports at startup. The SLM takes the git `ref` of the playbooks from the
imported tag and replaces `${capability.version}` in the image name with it, so the playbooks of tag `1.1.0` run in
`ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:1.1.0`. Because of `issueResourceCertificate`,
Resource Management issues the resource certificate and passes it with the platform information to the job; because of
`issueResourceClientCredentials`, it creates a Keycloak client for the resource and passes its id and secret as
`slm_secrets.params.resource_client_id` / `resource_client_secret`.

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
    resource_client_id: resource-6f1c2d1e-1234-4c3b-9a55-0b9a3e7c1f00
    resource_client_secret: "..."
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

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`
  (ansible-core 2.22, Python 3.13; pinned via `ARG BASE_IMAGE`; the base image is versioned independently of the SLM) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:X.Y.Z`,
the branch `main` builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:${capability.version}`, i.e. with the tag the
capability is imported from.

## Tests

The playbooks are tested with molecule **in the execution environment of the capability**, i.e. with exactly the
ansible-core, collections and Python packages the SLM runs them with: the test image
`ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:<tag>-molecule` is the execution environment plus
molecule (built by `.github/workflows/build-execution-environment.yml` next to the execution environment: tag `X.Y.Z` ->
`:X.Y.Z-molecule`, `main` -> `:main-molecule`, pull requests build only).

**Container tests** (scenario `molecule/container`, workflow `.github/workflows/molecule.yml` with the shared workflow
`molecule-container-test.yml` of Eclipse SLM): on every pull request, on pushes to `main`, weekly (Monday 04:17 UTC,
to detect breakage from updated distribution images) and manually. One job per platform builds a privileged container
with systemd from the official distribution image and runs

1. `install.yml` (the `INSTALL` action) with the variables the SLM passes (`molecule/container/extra-vars.yml`; the
   resource certificate is signed by a test CA that `prepare.yml` creates),
2. verify: Java 21, jar, resource certificate and key (owner `slm`, mode `0600`) installed, environment file (owner
   `root`, mode `0600`) referenced by the unit and parsed by systemd into the expected `AAS_AUTH_*` values (the test
   secret contains characters that need escaping), no secret on the command line, the CA trusted in the
   system store and the Java `cacerts` keystore, unit enabled with user `slm` and the resource id and started by
   systemd, user `slm` in the group `docker`, iptables rule for port 48048,
3. `uninstall.yml` (the `UNINSTALL` action) and verify: unit file, environment file and installation directory removed, unit unknown to
   systemd, user `slm` removed, iptables rule removed.

The service itself does not keep running in the test: on start it registers at the AAS registry of the SLM, which does
not exist there, so only its start is checked, not that it answers on port 48048. `molecule/container/prepare.yml`
makes the container look like a typical resource: iptables installed and the group `docker` present (the role fails
if the group does not exist although it is meant to be optional). Uninstall does not remove Java and the trusted CA.
Run it locally (Docker on a cgroup v2 host, the repository writable for uid 1000):

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  -v "$PWD:$PWD" -w "$PWD" -e MOLECULE_IMAGE=debian:13 -e MOLECULE_PLATFORM_NAME=debian13 \
  ghcr.io/eclipse-slm/ansible-ee-resource-self-description-service:main-molecule molecule test -s container
```

Containers share the kernel of the runner, so the firewall rule is only checked inside the container's network
namespace. Approach and limits: `ee/README.md` (section *Molecule tests*) in
[eclipse-slm/slm-ansible-service](https://github.com/eclipse-slm/slm-ansible-service).

### Test matrix

| Operating system | GitHub Actions (containers) | Jenkins (VMs) |
|---|---|---|
| Ubuntu 26.04 | ✓ `ubuntu:26.04` | – |
| Ubuntu 24.04 | ✓ `ubuntu:24.04` | – |
| Ubuntu 22.04 | ✓ `ubuntu:22.04` | – |
| Ubuntu 20.04, 18.04 | – (end of life, systemd not reliable in containers on cgroup v2) | – |
| Debian 13 | ✓ `debian:13` | – |
| Debian 12 | ✓ `debian:12` | – |
| Debian 11 | – (end of life, systemd not reliable in containers on cgroup v2) | – |
| RHEL family (CentOS, AlmaLinux) | – (not supported: the role uses apt/dpkg) | – |
| Windows | – (not supported by the capability) | – |

This repository has no `Jenkinsfile`, so there are no VM tests; the scenarios in `roles/setup/molecule/` are old VM
scenarios (vSphere templates, AWX era) that no pipeline runs. Only `x86_64` is tested.

## Compatibility

| SLM version | capability version | playbook contract | notes | automated tests |
|---|---|---|---|---|
| 1.3.0 | – | – | not shipped | – |
| 1.4.0 | 1.0.0 | – | executed by AWX | – |
| 1.5.0 | 1.1.0 | 1.0 | executed by the `ansible_service`, ansible-core 2.17 (`ansible-ee-base:1.0.0`) | – |
| 1.5.0 | `main` (next release) | 1.0 | executed by the `ansible_service`, ansible-core 2.22 (`ee-base:2.22-1`); needs Resource Management with `issueResourceClientCredentials` (Keycloak client per resource) | containers: Ubuntu 22.04/24.04/26.04, Debian 12/13 (see [Test matrix](#test-matrix)) |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): the major
version must equal the SLM's and the minor version must not be greater than the SLM's; the SLM rejects incompatible
capabilities at import.

## License

Apache License 2.0, see [LICENSE](LICENSE).
