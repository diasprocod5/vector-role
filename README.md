# Ansible Role: vector

## Description

Deploy and configure Vector observability data pipeline using Ansible. The role downloads the binary distribution, creates necessary directories, deploys the configuration and systemd unit file, and ensures the service is running.

## Requirements

- Ansible >= 2.10
- Target OS: Debian / Ubuntu / RHEL / CentOS (systemd-based Linux distributions)
- Root privileges (`become: true`)

## Role Variables

Available variables are listed below along with their default values (see `defaults/main.yml` and `vars/main.yml`):

| Name | Default Value | Description |
| :--- | :--- | :--- |
| `vector_version` | `"0.34.0"` | Version of Vector to install. |
| `vector_arch` | `"x86_64-unknown-linux-gnu"` | Target system architecture for the Vector archive. |
| `vector_install_dir` | `"/opt/vector"` | Directory where Vector binaries will be unpacked. |
| `vector_config_dir` | `"/etc/vector"` | Path to the directory with Vector configuration (`vector.yaml`). |
| `vector_data_dir` | `"/var/lib/vector"` | Path to the Vector state and buffer data directory. |

## Dependencies

None.

## Example Playbook

```yaml
---
- name: Install and configure Vector
  hosts: vector
  become: true
  roles:
    - role: vector
      vars:
        vector_version: "0.34.0"
```

## License

MIT

## Author Information

This role was created by Maks as part of the Netology DevOps course.
