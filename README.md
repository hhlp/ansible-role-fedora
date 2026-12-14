# Fedora Workstation — Ansible

A production-style Ansible project for configuring a Fedora workstation from a clean installation. It modernizes the original `hhlp/ansible-role-fedora` repository into a reusable role with feature switches, tags, validation, idempotent modules, dependency management, linting, and CI.

## Start here

[First run](#first-run) · [Make targets](#make-targets) · [Tags](#tags) ·
[Toolbx Manager](#toolbx-manager) · [Troubleshooting](#troubleshooting) ·
[GitHub Actions](#github-actions)

Run `site.yml` as your desktop user. It imports [the local play](playbooks/local.yml),
loads [workstation overrides](group_vars/all.yml) and applies the
[fedora_workstation role](roles/fedora_workstation/tasks/main.yml) to localhost.
Ansible uses sudo for system changes. Keep your normal user account and HOME
when starting Ansible so that user integrations target the correct account.

**Review the defaults before applying.** A full run can change the hostname
to `FedoraBox`, enable third-party repositories, install remote RPMs, run
upstream installers and configure Docker, VS Code and global npm tools.
Use the [tag reference](#tags) to start with a smaller selection.

## Supported target

This role is designed for Fedora Workstation and uses DNF5. By default it accepts any Fedora release; for tightly controlled environments set `fedora_workstation_supported_releases`, for example:

```yaml
fedora_workstation_supported_releases:
  - '43'
  - '44'
```

Individual third-party vendors may support fewer Fedora releases than Fedora itself. Review enabled repositories before upgrading Fedora.

## First run

### 1. Prepare Fedora

Install the controller tools and the system dependencies used by
`community.general.copr`. The general repository tasks run before the
Toolbx block, so they cannot rely on its dependency installation.

```bash
sudo dnf install git make ansible-core python3-dnf dnf-plugins-core
git clone https://github.com/hhlp/ansible-role-fedora.git
cd ansible-role-fedora
```

If you already cloned the project, start in its root directory. Run the
following commands without `sudo`. The [inventory](inventory/hosts.yml)
uses a local connection and the Python interpreter running Ansible.

### 2. Install collections before listing tags

```bash
make requirements
make syntax
make list-tags
```

`make requirements` runs the following command from the [Makefile](Makefile).

```bash
ansible-galaxy collection install -r requirements.yml -p .ansible/collections
```

[requirements.yml](requirements.yml) requests `community.general >=13.0.0,<14.0.0`
and `ansible.posix >=2.0.0,<3.0.0`. These downloads live in the ignored
`.ansible/collections` directory. Repeat this step in each new clone and
after changes to the collection requirements.

### 3. Select features and preview changes

Review [role defaults](roles/fedora_workstation/defaults/main.yml), then
edit [group_vars/all.yml](group_vars/all.yml). Keep the existing Toolbx
settings unless you intend to change them. Inspect a subset first.

```bash
ansible-playbook site.yml --list-tasks --tags packages
ansible-playbook site.yml --tags packages --check --diff --ask-become-pass
```

For a full workstation preview, run `make check`. Check mode may skip
commands or encounter dependencies that would only exist after installation.
Review the selected tasks and any failures before applying changes.

### 4. Apply the reviewed scope

For the package selection above, run

```bash
ansible-playbook site.yml --tags packages --ask-become-pass
```

Use `make apply` only after reviewing the **full** configuration. A previous
`--tags` selection does not carry over to another invocation.

## Make targets

| Target | What it does |
| --- | --- |
| `make requirements` | Install the two Ansible collections into this clone. |
| `make syntax` | Parse `site.yml` with `--syntax-check`. |
| `make list-tags` | List tags exposed by `site.yml`. |
| `make lint` | Run `yamllint .` and `ansible-lint` with the [development tools](#github-actions). |
| `make check` | Preview the entire play with `--check --diff --ask-become-pass`. |
| `make apply` | Apply the entire play with `--ask-become-pass`. |

The targets are independent. Run `make requirements` before syntax, tag
or lint checks. After updating a clean checkout, repeat the checks.

```bash
git pull --ff-only
make requirements
make syntax
make list-tags
```

## Troubleshooting

### Ansible cannot resolve community.general.copr

If `--list-tags` reports `couldn't resolve module/action 'community.general.copr'`
in [repositories.yml](roles/fedora_workstation/tasks/repositories.yml),
Ansible cannot load the module while parsing static imports. This happens
before it evaluates feature switches or contacts a COPR project.

From the directory containing [ansible.cfg](ansible.cfg), check the active
configuration, reinstall the collections and verify module discovery.

```bash
ansible --version
ansible-config dump --only-changed
make requirements
ansible-galaxy collection list -p .ansible/collections
ansible-doc -t module community.general.copr
make syntax
make list-tags
```

Check that `ansible --version` reports this clone's `ansible.cfg`.
It sets `collections_path = .ansible/collections` and
`collections_scan_sys_path = False`. A global installation can therefore
be invisible. Check for environment overrides and use the same environment
for `ansible-galaxy`, `ansible-doc` and `ansible-playbook`.

If module discovery succeeds but execution fails importing `dnf`, verify
`python3-dnf` and `dnf-plugins-core` on Fedora. A virtual environment used
for linting may lack system Python bindings. Use the Fedora controller
environment for workstation changes.

## Repository layout

| Path | Purpose |
| --- | --- |
| [site.yml](site.yml) and [playbooks/local.yml](playbooks/local.yml) | Local entry point and explicit workstation overrides. |
| [playbooks/workstation.yml](playbooks/workstation.yml) | Separate play for a `workstation` inventory group. The supplied inventory defines only localhost. |
| [defaults/main.yml](roles/fedora_workstation/defaults/main.yml) | Feature switches, package profiles and software catalogs. |
| [tasks/main.yml](roles/fedora_workstation/tasks/main.yml) | Static imports, execution order, conditions and tags. |
| [handlers](roles/fedora_workstation/handlers/) | Service handlers. |
| [CI workflow](.github/workflows/ansible-lint.yml) | Automated checks on pushes and pull requests. |

## Feature switches

The active settings live in `roles/fedora_workstation/defaults/main.yml`.
Override role defaults in `group_vars/all.yml` for `site.yml`.

For example, select a smaller package profile set and add Podman:

```yaml
fedora_workstation_profiles:
  - base
  - development
  - python

fedora_workstation_extra_packages:
  - podman
```

## Package profiles

The historical workstation package catalog has been split into reusable profiles instead of being installed as one monolithic transaction. The available profiles are:

```text
base
development
python
rust
java
mainframe
virtualization
networking
security
data_science
multimedia
latex
gnome
optional_desktop
```

Select only the profiles required by the target machine:

```yaml
fedora_workstation_profiles:
  - base
  - development
  - python
  - rust
  - virtualization
  - networking
```

The role validates profile names before installation. Unknown profile names fail early with a list of valid profiles. Packages from the selected profiles and `fedora_workstation_extra_packages` are merged and de-duplicated before being passed to `ansible.builtin.dnf5`.

The `mainframe` profile is intentionally empty until Fedora-native packages are explicitly selected for that workflow; mainframe tooling should not be guessed or silently installed.

The legacy source list remains available in `group_vars/legacy-package-catalog.yml.example` for auditing and migration history.

## Tags

The 38 tags below follow the import order in [tasks/main.yml](roles/fedora_workstation/tasks/main.yml).
Each switch name in the table takes the prefix `fedora_workstation_enable_`.
For example, `python_tools` means `fedora_workstation_enable_python_tools`.
Where several switches appear, any enabled switch selects the block and
individual tasks can have extra conditions. Defaults follow the same order.

| Tags on the import | Task file | Switch suffixes | Defaults |
| --- | --- | --- | --- |
| `always` | [validate.yml](roles/fedora_workstation/tasks/validate.yml) | — | Always |
| `base` | [base.yml](roles/fedora_workstation/tasks/base.yml) | — | Selected by tag or full run |
| `repositories`, `repos`, `copr`, `remote_rpms` | [repositories.yml](roles/fedora_workstation/tasks/repositories.yml) | `repositories` | on |
| `mongodb` | [mongodb.yml](roles/fedora_workstation/tasks/mongodb.yml) | `mongodb` | off |
| `github_cli`, `gh` | [github_cli.yml](roles/fedora_workstation/tasks/github_cli.yml) | `github_cli` | on |
| `browsers` | [browsers.yml](roles/fedora_workstation/tasks/browsers.yml) | `browsers` | on |
| `balena`, `etcher` | [balena.yml](roles/fedora_workstation/tasks/balena.yml) | `balena_etcher` | off |
| `anydesk`, `remote_access` | [remote_access.yml](roles/fedora_workstation/tasks/remote_access.yml) | `anydesk` | off |
| `warp` | [warp.yml](roles/fedora_workstation/tasks/warp.yml) | `warp` | on |
| `hashicorp`, `terraform` | [hashicorp.yml](roles/fedora_workstation/tasks/hashicorp.yml) | `terraform` | on |
| `shell`, `zsh` | [shell.yml](roles/fedora_workstation/tasks/shell.yml) | `oh_my_zsh`, `zplug` | on, on |
| `local_tools`, `acl_restore`, `kompose`, `dysk`, `wcurl` | [local_tools.yml](roles/fedora_workstation/tasks/local_tools.yml) | `acl_restore`, `local_kompose`, `dysk`, `wcurl` | off, on, on, on |
| `packages` | [packages.yml](roles/fedora_workstation/tasks/packages.yml) | `packages` | on |
| `toolbx`, `tbxmanager` | [toolbx.yml](roles/fedora_workstation/tasks/toolbx.yml) | `toolbx` | off |
| `flatpak` | [flatpak.yml](roles/fedora_workstation/tasks/flatpak.yml) | `flatpak` | on |
| `python`, `pipx` | [python_tools.yml](roles/fedora_workstation/tasks/python_tools.yml) | `python_tools` | off |
| `uv_upgrade`, `never` | [python_upgrade.yml](roles/fedora_workstation/tasks/python_upgrade.yml) | — | Explicit `--tags uv_upgrade` only |
| `docker` | [docker.yml](roles/fedora_workstation/tasks/docker.yml) | `docker` | on |
| `vscode` | [vscode.yml](roles/fedora_workstation/tasks/vscode.yml) | `vscode` | on |
| `nvidia` | [nvidia.yml](roles/fedora_workstation/tasks/nvidia.yml) | `nvidia` | off |
| `ai` | [ai.yml](roles/fedora_workstation/tasks/ai.yml) | `ai_clis` | on |
| `specify` | [specify.yml](roles/fedora_workstation/tasks/specify.yml) | `specify` | off |
| `optional_installers` | [optional_installers.yml](roles/fedora_workstation/tasks/optional_installers.yml) | `superfile`, `fx`, `doggo`, `antigravity_cli`, `warp_agent_cli` | on, on, on, on, on |

- Tags on one row select the **same imported file**. For example, `--tags copr`
  can also configure RPM Fusion, repository files and remote RPMs.
  Likewise, `--tags dysk` can run other enabled local tools.
- `always` validates Fedora and resolves the desktop account even on a
  targeted run. `base` handles hostname, metadata and optional upgrades.
- A tag selects tasks while `when` still decides whether they run.
  `--list-tasks` shows candidates, including tasks that may later be skipped.
- A comma-separated list selects the union of tags. Execution follows the
  role order. Skipping a shared tag excludes its entire imported group.

```bash
make list-tags
ansible-playbook site.yml --list-tasks --tags repos,packages
ansible-playbook site.yml --tags gh,terraform --check --diff --ask-become-pass
ansible-playbook site.yml --skip-tags optional_installers,ai --list-tasks
```

The `python` tag manages [uv applications](#python-tools). The `python`
package profile belongs to `packages`. Likewise, `toolbx` and `tbxmanager`
select the manager integration, while `copr` selects the general repository block.

## Toolbx Manager

The role installs an RPM through DNF5. It no longer needs a source checkout,
`fedora_workstation_toolbx_source` or `make install`. The system executable
defaults to `/usr/bin/tbxmanager`. A previous copy in `~/.local/bin` can
still take precedence in an interactive shell. Compare `type -a tbxmanager`
with `rpm -qf /usr/bin/tbxmanager` after installation.

The shipped [local settings](group_vars/all.yml) select desktop launchers
for `dev-cpp` and `dev-latex`, enable Starship and leave the timer unmanaged.
These settings take effect only when the feature is enabled. The role does
not build images or create containers.

```yaml
fedora_workstation_enable_toolbx: false
fedora_workstation_toolbx_copr: hhlp/toolbx-manager
fedora_workstation_toolbx_package: toolbx-manager
fedora_workstation_tbx_bin: /usr/bin/tbxmanager
fedora_workstation_toolbx_desktops:
  - profile: dev-cpp
    state: install
  - profile: dev-latex
    state: install
fedora_workstation_toolbx_features:
  starship: enable
  # timer: enable
```

Toolbx Manager is disabled by default. Before enabling it, verify that
`hhlp/toolbx-manager` publishes the `toolbx-manager` RPM for your Fedora release.
Override `fedora_workstation_toolbx_copr`, `fedora_workstation_toolbx_package`
and `fedora_workstation_tbx_bin` if your packaging differs.

Set `fedora_workstation_enable_toolbx: true` in `group_vars/all.yml` and run

```bash
ansible-playbook site.yml --tags toolbx --ask-become-pass
```

The role enables the COPR and installs toolbox, Podman and the manager with
DNF5. If either `fedora_workstation_enable_repositories` or
`fedora_workstation_enable_copr_repositories` is off, the RPM must already be installed
or available from an enabled repository. Run the playbook as the desktop
user. The role runs `/usr/bin/tbxmanager` without privilege escalation to
validate profiles and configure launchers, Starship and the optional timer.
Check mode skips user commands and package resolution when the repository
or its dependencies would first need to be installed.

## GitHub Spec Kit

Set `fedora_workstation_enable_specify: true` in `group_vars/all.yml` to
include Spec Kit in the workstation setup. The role installs Git and `uv`
with DNF5, then installs `specify-cli` from
[GitHub](https://github.com/github/spec-kit) into the workstation user's
`~/.local/bin` and verifies it with `specify version`.

To run just this feature, enable it for the invocation:

```bash
ansible-playbook site.yml --tags specify -e '{"fedora_workstation_enable_specify": true}' --ask-become-pass
```

## RPM Fusion and COPR

The general repository block enables RPM Fusion, COPR projects and remote
RPM installation by default. Review the 18 COPR entries and the configured
repository files in [defaults/main.yml](roles/fedora_workstation/defaults/main.yml).
To turn off these three sources while keeping configured repository files,
set the following overrides.

```yaml
fedora_workstation_enable_rpmfusion: false
fedora_workstation_enable_copr_repositories: false
fedora_workstation_enable_remote_rpms: false
```

To select a smaller COPR list, leave COPR enabled and replace the list.

```yaml
fedora_workstation_copr_repositories:
  - owner: atim
    project: bottom
  - owner: atim
    project: lazygit
```

Disabling a switch skips setup. It does not remove existing repositories.
Feature-specific repositories such as Docker also have their own switches.

## Remote RPMs

The role combines entries marked `enabled: true` in
`fedora_workstation_remote_rpm_catalog` with `fedora_workstation_remote_rpms`
and removes duplicate URLs. The extra list starts empty, but the catalog
includes enabled, version-pinned URLs. Review them before a fresh install.
Set `fedora_workstation_enable_remote_rpms: false` to skip both lists.

For an additional trusted URL, use the extra list.

```yaml
fedora_workstation_remote_rpms:
  - https://zoom.us/client/latest/zoom_x86_64.rpm
```

Prefer a signed vendor repository over a direct RPM whenever one is available.

## Third-party repositories and migrated tools

### MongoDB 8.0

The migrated task configures the MongoDB 8.0 Enterprise repository as enabled and the Community repository as disabled by default, then installs:

```yaml
fedora_workstation_mongodb_packages:
  - mongodb-mongosh
  - mongodb-enterprise-tools
  - mongodb-enterprise-database-tools-extra
```

Enable it with:

```yaml
fedora_workstation_enable_mongodb: true
```

### GitHub CLI

The role configures the official GitHub CLI RPM repository and installs `gh`:

```yaml
fedora_workstation_enable_github_cli: true
```

### Browsers

Enable the browser group and then choose individual repositories/packages:

```yaml
fedora_workstation_enable_browsers: true
fedora_workstation_enable_brave: true
fedora_workstation_enable_edge: true
fedora_workstation_enable_vivaldi: true
```

### HashiCorp / Terraform

Terraform is fully implemented in `tasks/hashicorp.yml`; it is not a future placeholder. The task installs the HashiCorp Fedora repository file and then installs `terraform` through DNF5:

```yaml
fedora_workstation_enable_terraform: true
```

### Shell and local tools

The Git-based shell setup preserves Oh My Zsh, `zsh-autosuggestions`, `zsh-syntax-highlighting`, `zsh-autocomplete`, and zplug. Local-tool tasks preserve ACL restoration, an optional local `kompose` binary, `dysk`, and `wcurl` plus its man page.

```yaml
fedora_workstation_enable_oh_my_zsh: true
fedora_workstation_enable_zsh_plugins: true
fedora_workstation_enable_zplug: true
fedora_workstation_enable_acl_restore: false
fedora_workstation_enable_local_kompose: false
fedora_workstation_enable_dysk: true
fedora_workstation_enable_wcurl: true
```

### Optional installer scripts

The original source also uses upstream shell installers for Superfile, `fx`, `doggo`, Antigravity CLI, and Warp Agent CLI. All five switches are enabled by default. Review these scripts before applying the role. To skip them, use the following overrides.

```yaml
fedora_workstation_enable_superfile: false
fedora_workstation_enable_fx: false
fedora_workstation_enable_doggo: false
fedora_workstation_enable_antigravity_cli: false
fedora_workstation_enable_warp_agent_cli: false
```

## Flatpak

Flatpak uses `community.general.flatpak` and `community.general.flatpak_remote`. The default method is per-user:

```yaml
fedora_workstation_flatpak_method: user
fedora_workstation_flatpak_packages:
  - com.bitwarden.desktop
  - com.github.tchx84.Flatseal
  - md.obsidian.Obsidian
```

To install system-wide:

```yaml
fedora_workstation_flatpak_method: system
```

## Python tools

Both `python` and the compatibility tag `pipx` run
[python_tools.yml](roles/fedora_workstation/tasks/python_tools.yml).
It installs applications with `/usr/bin/uv tool install` as the desktop user.
Installation is off by default. The role installs the `uv` RPM and uses
an empty mapping for per-tool dependencies unless you override these
defaults. For example, to install only Black and HTTPie, use the following
settings in `group_vars/all.yml`.

```yaml
fedora_workstation_enable_python_tools: true
fedora_workstation_python_tools_packages:
  - uv
fedora_workstation_python_tools_extra: {}
fedora_workstation_python_tools:
  - black
  - httpie
```

```bash
ansible-playbook site.yml --tags python --ask-become-pass
uv tool list
```

The role checks for a tool receipt before installation. On a clean host,
check mode can fail at `uv tool dir` if uv is not installed yet.

### Upgrade installed uv tools

With `/usr/bin/uv` already installed, run the following command as the
desktop user to upgrade **all** their uv tools, including tools outside
the role's installation list.

```bash
ansible-playbook site.yml --tags uv_upgrade --ask-become-pass
```

This runs `uv tool upgrade --all` independently of the Python installation
switch. The `never` tag excludes it from routine runs. The task also checks
for an explicit `uv_upgrade` selection, so `--tags python`, `--tags pipx`
and `--tags never` alone cannot trigger an upgrade.

## Docker

Docker is enabled by default. Set this switch to `false` to skip it.

```yaml
fedora_workstation_enable_docker: true
```

The role installs:

```text
docker-ce
docker-ce-cli
containerd.io
docker-buildx-plugin
docker-compose-plugin
```

Use Compose v2 as:

```bash
docker compose version
```

The role can manage `/etc/docker/daemon.json` from structured YAML:

```yaml
fedora_workstation_docker_daemon_config:
  log-driver: journald
  features:
    containerd-snapshotter: true
```

Users added to the `docker` group gain root-equivalent control through the Docker daemon. Only add trusted local users. Log out and back in after group membership changes.

## Visual Studio Code

VS Code is enabled by default. Set this switch to `false` to skip it.

```yaml
fedora_workstation_enable_vscode: true
```

The extension catalog groups 163 distinct extension IDs into 17 profiles.

The available VS Code profiles are:

```text
editor_productivity
git_scm
docs_markdown
web
python
c_cpp
java
rust
go
databases
containers_kubernetes
cloud_remote
remote_collaboration
devops_iac
mainframe
ruby
ai
```

VS Code is enabled by default. The default profile selection includes all profiles from the historical catalog. Override `fedora_workstation_vscode_profiles` in `group_vars/all.yml` for a smaller workstation.

For example:

```yaml
fedora_workstation_vscode_profiles:
  - editor_productivity
  - git_scm
  - docs_markdown
  - python
  - devops_iac
  - mainframe
```

The `mainframe` profile contains the Broadcom Code4z/COBOL/JCL/HLASM/REXX/Endevor/debugger extensions together with IBM Z Open Editor and the Zowe extensions.

Add workstation-specific extensions with:

```yaml
fedora_workstation_vscode_extra_extensions:
  - tamasfe.even-better-toml
```

The older `fedora_workstation_vscode_extensions` variable is retained as a compatibility list and is merged with the selected profiles and extras. Historical duplicates are preserved separately in `fedora_workstation_vscode_duplicate_extensions` for audit only.

At runtime the role validates requested profile names, expands the profile lists, de-duplicates the requested set, queries `code --list-extensions`, and installs only missing extensions for `fedora_workstation_user`. User `settings.json`, keybindings, and snippets are deliberately not overwritten by default.

## NVIDIA

NVIDIA support is opt-in:

```yaml
fedora_workstation_enable_nvidia: true
```

The role assumes RPM Fusion Nonfree is enabled. Secure Boot systems may also require signing/enrolling the NVIDIA kernel module; that workflow should be handled separately rather than hidden inside a generic package task.

## AI command-line tools

The AI block is enabled by default and installs the latest configured npm packages globally. Review authentication and subscription requirements before use.

```yaml
fedora_workstation_enable_ai_clis: true
```

They are installed with npm from the package names in `fedora_workstation_ai_npm_packages`.

## GitHub Actions

[Ansible quality](.github/workflows/ansible-lint.yml) runs on pushes and pull
requests. The [lint job](https://github.com/hhlp/ansible-role-fedora/actions/workflows/ansible-lint.yml)
checks out the repository on Ubuntu, sets up Python 3.12, installs
[development dependencies](requirements-dev.txt) and collections, then
runs YAML lint, Ansible lint and the syntax check in that order.

To reproduce the checks locally, use a separate development environment.
The project requests `ansible-core>=2.18,<2.21`, `ansible-lint>=25.0`
and `yamllint>=1.35`. Use Python 3.12 to match CI.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
make requirements
make lint
make syntax
make list-tags
deactivate
```

The last tag listing is an additional local check. CI installs its own
collections on each run, so a green job can coexist with missing collections
in a local clone. CI does not apply the role, check RPM availability or test
the Fedora desktop session. Run `make check` on the target before applying.

## Idempotency

A professional workstation playbook should be safe to rerun. This project therefore prefers Ansible modules over shell commands and declares desired state with `state: present` wherever practical.

Some third-party installers, mutable upstream `latest` versions, GNOME user-session configuration, and vendor repositories can still change independently of this repository. Treat `--check --diff` as part of routine maintenance.

## Migrating your original package list

The original repository contains a very large workstation package catalog and many third-party applications. Do not make that entire historical list a mandatory baseline. Instead, migrate packages you still use into:

```yaml
fedora_workstation_extra_packages:
  - package-one
  - package-two
```

Keep feature-specific packages with their feature (Docker, NVIDIA, VS Code, etc.). This prevents one unavailable package from blocking a complete workstation bootstrap.

## Security notes

- Review every third-party repository and GPG key before enabling it.
- Avoid `disable_gpg_check: true` unless you have a documented reason.
- Avoid `curl | sh` installers in unattended configuration management.
- Do not store API tokens, passwords, or private keys in plain YAML. Use Ansible Vault or an external secret manager.
- Treat Docker group membership as privileged access.
- Pin collection ranges and test upgrades in CI before deploying them broadly.

## Software catalogs

The [role defaults](roles/fedora_workstation/defaults/main.yml) contain
the COPR, remote RPM and Flatpak catalogs. Review these lists together with
your selected package profiles. The Flatpak legacy source IDs are retained
for migration reference. Use current application IDs for installation.
