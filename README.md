<!-- roles/ansible_role_routeros_firewall/README.md -->

# ansible_role_routeros_firewall

[![Molecule](https://github.com/ceso/ansible_role_routeros_firewall/actions/workflows/molecule.yml/badge.svg)](https://github.com/ceso/ansible_role_routeros_firewall/actions/workflows/molecule.yml)

Manages the firewall of a MikroTik RouterOS device: connection tracking, address lists and the mangle, NAT, filter and raw rules, for IPv4 and IPv6.

> [!WARNING]
> On a new device run the whole role first: the raw or filter rules alone can lock you out.

# Requirements

- RouterOS 7.24 or later
- The collections in `requirements.yml` and the Python packages in `requirements.txt`

# Role variables

The lists take RouterOS entries, with the option names of RouterOS, in the order they get on the device. Each rule list replaces the whole table; an empty one removes every rule of it.

## IPv4

| Name | Description | Default |
|------|-------------|---------|
| `routeros_firewall_ipv4_connection_tracking` | Options of `/ip firewall connection tracking` | `{enabled: "auto"}` |
| `routeros_firewall_ipv4_address_list_names` | Address lists the role manages | `[]` |
| `routeros_firewall_ipv4_address_lists` | Their entries, `/ip firewall address-list` | `[]` |
| `routeros_firewall_ipv4_mangle_rules` | `/ip firewall mangle` | `[]` |
| `routeros_firewall_ipv4_nat_rules` | `/ip firewall nat` | `[]` |
| `routeros_firewall_ipv4_filter_rules` | `/ip firewall filter`, required | `[]` |
| `routeros_firewall_ipv4_raw_rules` | `/ip firewall raw` | `[]` |

## IPv6

| Name | Description | Default |
|------|-------------|---------|
| `routeros_firewall_ipv6_address_list_names` | Address lists the role manages | `[]` |
| `routeros_firewall_ipv6_address_lists` | Their entries, `/ipv6 firewall address-list` | `[]` |
| `routeros_firewall_ipv6_mangle_rules` | `/ipv6 firewall mangle` | `[]` |
| `routeros_firewall_ipv6_nat_rules` | `/ipv6 firewall nat` | `[]` |
| `routeros_firewall_ipv6_filter_rules` | `/ipv6 firewall filter` | `[]` |
| `routeros_firewall_ipv6_raw_rules` | `/ipv6 firewall raw` | `[]` |

# Dependencies

None.

# Example Playbook

```yaml
- name: Configure RouterOS firewall
  hosts: routers
  connection: local
  gather_facts: false
  module_defaults:
    group/community.routeros.api:
      hostname: "{{ ansible_host }}"
      username: "{{ api_username }}"
      password: "{{ api_password }}"
      tls: true
  roles:
    - role: ansible_role_routeros_firewall
      routeros_firewall_ipv4_address_list_names:
        - "MGMT"
      routeros_firewall_ipv4_address_lists:
        - list: "MGMT"
          address: "192.168.3.0/24"
      routeros_firewall_ipv4_filter_rules:
        - chain: "input"
          action: "accept"
          connection-state: "established,related,untracked"
        - chain: "input"
          action: "accept"
          src-address-list: "MGMT"
        - chain: "input"
          action: "drop"
```

# Tags

`firewall`, `ipv4`, `ipv6`, `connection_tracking`, `address_lists`, `mangle`, `nat`, `filter`, `raw`.

# License

MIT

<!-- eof -->
