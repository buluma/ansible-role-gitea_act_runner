# Gitea Actions runner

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
