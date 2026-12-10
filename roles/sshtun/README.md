[![License](https://img.shields.io/badge/license-MIT%20License-brightgreen.svg)](https://opensource.org/licenses/MIT)
# almaops.common.sshtun

Manage SSH tunnels as systemd units.

## Example usage
This role generates individual SSH key pair per tenant.

```
- name: Enable tunnels
  hosts: jumphost
  become: true
  vars:
    sshtun_tenants:
      - name: "clouda" # maps to sshtun@clouda
        remote_host: "clouda.example.com"
        remote_port: "22"
        remote_user: "sshtun"
        forward_rules:
          - "-R 127.0.0.1:2222:127.0.0.1:22"
        enabled: true # Toggles sshtun@<tenant name> systemd unit
      - name: "cloudb" # maps to sshtun@cloudb
        remote_host: "cloudb.example.com"
        remote_port: "22"
        remote_user: "sshtun"
        forward_rules:
          - "-L 127.0.0.1:2222:127.0.0.1:22"
  roles:
    - role: almaops.common.sshtun
```

## License
MIT
