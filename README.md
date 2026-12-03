# [Ansible role gitea_act_runner](#ansible-role-gitea_act_runner)

Install and manage a Gitea Actions runner on Linux with systemd.

|GitHub|Issues|Pull Requests|Version|Downloads|
|------|------|-------------|-------|---------|
|[![github](https://github.com/buluma/ansible-role-gitea_act_runner/actions/workflows/molecule.yml/badge.svg)](https://github.com/buluma/ansible-role-gitea_act_runner/actions/workflows/molecule.yml)|[![Issues](https://img.shields.io/github/issues/buluma/ansible-role-gitea_act_runner.svg)](https://github.com/buluma/ansible-role-gitea_act_runner/issues/)|[![PullRequests](https://img.shields.io/github/issues-pr-closed-raw/buluma/ansible-role-gitea_act_runner.svg)](https://github.com/buluma/ansible-role-gitea_act_runner/pulls/)|[![Version](https://img.shields.io/github/release/buluma/ansible-role-gitea_act_runner.svg)](https://github.com/buluma/ansible-role-gitea_act_runner/releases/)|[![Ansible Role](https://img.shields.io/ansible/role/d/buluma/gitea_act_runner)](https://galaxy.ansible.com/ui/standalone/roles/buluma/gitea_act_runner/documentation)|

## [Example Playbook](#example-playbook)

This example is taken from [`molecule/default/converge.yml`](https://github.com/buluma/ansible-role-gitea_act_runner/blob/master/molecule/default/converge.yml). The Molecule workflow runs this scenario.

```yaml
---
- name: Converge gitea act runner
  hosts: all
  become: true
  vars:
    gitea_act_runner_instance_url: "{{ lookup('ansible.builtin.env', 'GITEA_TEST_INSTANCE_URL') }}"
    gitea_act_runner_registration_token: "{{ lookup('ansible.builtin.env', 'GITEA_TEST_REGISTRATION_TOKEN') }}"
  roles:
    - role: ansible-role-gitea_act_runner
```

The machine needs to be prepared. In CI this is done using [`molecule/default/prepare.yml`](https://github.com/buluma/ansible-role-gitea_act_runner/blob/master/molecule/default/prepare.yml):

```yaml
---
- name: Prepare Molecule host
  hosts: all
  become: true
  gather_facts: false
  roles:
    - role: buluma.bootstrap
```

## Usage

Installs a checksum-verified Gitea Actions runner binary, registers the runner once, and starts and enables it with systemd. Run the role with privilege escalation on Linux. The default downloads cover x86-64 and ARM64.

```yaml
- name: Configure Gitea Actions runners
  hosts: runners
  become: true
  roles:
    - role: buluma.gitea_act_runner
      vars:
        gitea_act_runner_instance_url: https://git.example.org
        gitea_act_runner_registration_token: "{{ vault_gitea_act_runner_token }}"
```

Supply the registration token from Ansible Vault or another secret source. Registration reads it on stdin and masks the task output. The runner stores its own credential in `/var/lib/gitea-act-runner/.runner` with mode `0600`. Keep this file to retain the runner identity across runs. The instance URL, registration token and runner name are used only for initial registration. To change the instance or name, stop the runner, remove its registration in Gitea and remove the local `.runner` file before applying the role again.

By default, the runner advertises `linux:host` and executes jobs under the dedicated runner account. Set `gitea_act_runner_docker: true` to advertise `ubuntu-latest` with `gitea_act_runner_docker_image`. Docker mode requires an existing local Docker service and socket accessible to `gitea_act_runner_docker_group` (default `docker`). The runner process gains Docker socket access through its systemd unit. Jobs need network access to the Gitea instance, and Docker mode needs access to the image registry. Choose a runner host and registration scope appropriate for the workflows you trust.

Override `gitea_act_runner_labels` for custom labels, `gitea_act_runner_version` to select a release, or `gitea_act_runner_download_url` and `gitea_act_runner_checksum` to use a mirror.

## [Role Variables](#role-variables)

The default values for the variables are set in [`defaults/main.yml`](https://github.com/buluma/ansible-role-gitea_act_runner/blob/master/defaults/main.yml):

```yaml
---
gitea_act_runner_version: "0.2.13"
gitea_act_runner_arch: "{{ {'x86_64': 'amd64', 'aarch64': 'arm64'}[ansible_facts['architecture']] }}"
gitea_act_runner_download_url: "https://dl.gitea.com/gitea-runner/{{ gitea_act_runner_version }}/act_runner-{{ gitea_act_runner_version }}-linux-{{ gitea_act_runner_arch }}"
gitea_act_runner_checksum: "sha256:{{ gitea_act_runner_download_url }}.sha256"

gitea_act_runner_instance_url: ""
gitea_act_runner_registration_token: ""
gitea_act_runner_name: "{{ inventory_hostname }}"
gitea_act_runner_docker: false
gitea_act_runner_docker_group: docker
gitea_act_runner_docker_image: "docker.gitea.com/runner-images:ubuntu-latest"
gitea_act_runner_labels: "{{ ['ubuntu-latest:docker://' ~ gitea_act_runner_docker_image] if gitea_act_runner_docker | bool else ['linux:host'] }}"
```

## [Requirements](#requirements)

- pip packages listed in [requirements.txt](https://github.com/buluma/ansible-role-gitea_act_runner/blob/master/requirements.txt).


## [Context](#context)

This role is part of many compatible roles. Have a look at [the documentation of these roles](https://buluma.github.io/) for further information.

Here is an overview of related roles:

![dependencies](https://raw.githubusercontent.com/buluma/ansible-role-gitea_act_runner/png/requirements.png "Dependencies")

## [Compatibility](#compatibility)

The Molecule workflow targets these [container images](https://hub.docker.com/u/buluma):

|container|tags|
|---------|----|
|[EL](https://hub.docker.com/r/buluma/docker-molecule-images)|10, 9|
|[Debian](https://hub.docker.com/r/buluma/docker-molecule-images)|all|
|[Fedora](https://hub.docker.com/r/buluma/docker-molecule-images)|44, 43|
|[Ubuntu](https://hub.docker.com/r/buluma/docker-molecule-images)|all|

The minimum version of Ansible required is 2.19.

If you find issues, please register them on [GitHub](https://github.com/buluma/ansible-role-gitea_act_runner/issues).

## [License](#license)

[Apache-2.0](https://github.com/buluma/ansible-role-gitea_act_runner/blob/master/LICENSE).

## [Author Information](#author-information)

[buluma](https://buluma.github.io/)
