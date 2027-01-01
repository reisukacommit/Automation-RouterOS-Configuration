# Automation RouterOS Configuration

An Ansible playbook that configures two MikroTik routers (RouterOS v7): identity, DNS, a LAN with DHCP on `ether2`, NAT through `ether1`, and OSPF.

> **Note:** the playbook needs the fixes under [Known issues](#known-issues) before it will run successfully.

## What it does

| Role | Tasks |
|---|---|
| `Basic_Configuration` | Sets the router identity and the DNS server (`8.8.8.8`) |
| `setup_ether2` | Adds an IP address on `ether2`, creates an IP pool and DHCP server, and adds a masquerade NAT rule on `ether1` |
| `routing_ospf` | Creates an OSPF instance and backbone area (`0.0.0.0`) on `ether1` and `ether2` |

## Addressing

| Host | Identity | Management IP | `ether2` address | Router ID |
|---|---|---|---|---|
| Router1 | R1 | `10.10.10.7` | `20.20.20.1/24` | `1.1.1.1` |
| Router2 | R2 | `10.10.10.6` | `30.30.30.1/24` | `2.2.2.2` |

The playbook assumes `ether1` is the uplink that connects the routers and your control machine, and `ether2` faces the LAN.

## Project structure

```
.
├── ansible.cfg
├── hosts                     # Inventory
├── playbook.yml              # Main playbook
├── group_vars/
│   └── Router_Mikrotik.yml   # Connection settings
├── host_vars/                # Per-router variables
│   ├── Router1.yml
│   └── Router2.yml
└── roles/
    ├── Basic_Configuration/
    ├── setup_ether2/
    └── routing_ospf/
```

## Requirements

- A Linux control machine (or WSL) with Ansible
- Two MikroTik routers or CHR virtual machines running RouterOS v7
- SSH enabled on each router and reachable from the control machine

Install the dependencies:

```bash
pip install ansible paramiko
ansible-galaxy collection install community.routeros ansible.netcommon
```

## Setup

1. Clone the repository.

   ```bash
   git clone https://github.com/reisukacommit/Automation-RouterOS-Configuration.git
   cd Automation-RouterOS-Configuration
   ```

2. On each router, give `ether1` its management IP and create the SSH user listed in its variable file.

3. Edit `host_vars/Router1.yml` and `host_vars/Router2.yml` to match your network.

| Variable | Description |
|---|---|
| `ansible_host` | Management IP of the router |
| `ansible_user`, `ansible_password` | SSH login |
| `identity` | Router name |
| `ip_address` | Address and prefix for `ether2` |
| `ip_gateway` | LAN gateway given to DHCP clients |
| `ip_pool` | DHCP address range |
| `ip_net` | LAN network address (`/24` is fixed in the role) |
| `router_id` | OSPF router ID |

## Usage

Log in to each router once over SSH to accept its host key, then run:

```bash
ansible-playbook -i hosts playbook.yml
```

Run it on freshly configured routers. The tasks use `add` commands, so running the playbook again can fail or create duplicate entries.

## Verification

On either router:

```
/ip address print
/ip dhcp-server print
/routing ospf neighbor print
/ip route print
```

The neighbor should reach the `Full` state, and each router should learn the other router's LAN.

## Security

The credentials in this repository are lab examples stored in plain text. Don't use them in production. Use [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html) for real passwords.

## Known issues

1. **Host variables are not loaded.** Ansible expects `host_vars`, but the folder is named `hosts_vars`. Fix it with `git mv hosts_vars host_vars`.
2. **The IP pool command is invalid.** In `roles/setup_ether2/tasks/main.yml`, change `range:{{ ip_pool }}` to `ranges={{ ip_pool }}`.
3. **The OSPF network commands are RouterOS v6 syntax.** In `roles/routing_ospf/tasks/main.yml`, replace the two `network add` lines with:

   ```
   /routing ospf interface-template add area=backbone-area interfaces=ether1 type=broadcast
   /routing ospf interface-template add area=backbone-area interfaces=ether2 type=broadcast
   ```

   Also change `/routing ospf network print` to `/routing ospf interface-template print`.
4. **The DHCP pool includes the router's own address.** Start each pool at `.2`, for example `20.20.20.2-20.20.20.7`.
5. **DHCP clients may fail to resolve names through the router.** Add `allow-remote-requests=yes` to the `/ip dns set` command, and make sure your firewall blocks DNS requests from the uplink.
6. **`ansible.cfg` has the wrong section name.** Change `[default]` to `[defaults]`, after which `-i hosts` is optional.
