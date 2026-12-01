# almaops.common.ct_vaultwarden

This role installs Docker container with [Vaultwarden](https://github.com/dani-garcia/vaultwarden).

# Requirements

Docker engine with compose plugin, python3-docker

# Role Variables

see [./defaults/main.yml](./defaults/main.yml)


# Example Playbook

```
- hosts: vw_server
  become: true
  roles:
    - role: almaops.common.ct_vaultwarden
      vars:
        ct_vaultwarden_env_extra:
          DOMAIN: "https://vaultwarden.example.com"
          SIGNUPS_ALLOWED: "false"
          INVITATIONS_ALLOWED: "true"
          ADMIN_TOKEN: "{{ vaulted_super_secret }}"
```

# License

[MIT License](./LICENSE)
