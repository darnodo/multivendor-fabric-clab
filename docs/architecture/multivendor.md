# Multivendor: Cisco Catalyst 9000v

`campus-access2` is a Catalyst 9000v (IOS-XE 17.15.1, containerlab kind `cisco_cat9kv`);
every other switch is Arista cEOS. Same role, mgmt IP and links as the cEOS node it
replaces ([issue #1](https://github.com/darnodo/multivendor-fabric-clab/issues/1)).

## Node

| Item       | Value                                                                 |
| ---------- | --------------------------------------------------------------------- |
| Image      | `vrnetlab/cisco_cat9kv:17.15.01` (built with [vrnetlab](https://github.com/srl-labs/vrnetlab/tree/master/cisco/cat9kv)) |
| Resources  | 4 vCPU, 18 GB RAM, `/dev/kvm`                                         |
| Boot       | `Startup complete` after 15 to 25 min (24 min with the whole lab starting), data ports up ~4 min later          |
| Ready when | `campus-leaf3` lists it: `show lldp neighbors Ethernet1`              |
| Ports      | `Gi1/0/1`-`2` → `Port-channel10`, `Gi1/0/3` → `campus-host2`, `Gi1/0/4`-`8` are unwired vrnetlab dummies |
| Management | `Gi0/0` in `Mgmt-vrf` (`CLAB_MGMT_PASSTHROUGH`), all services sourced there |
| Config     | `configs/campus-access2.cfg`, applied once at first boot: a change needs a redeploy |

If the image was loaded with `docker import` instead of `docker load`, it has no
entrypoint and the node cannot start.

## core3

Second Catalyst ([issue #2](https://github.com/darnodo/multivendor-fabric-clab/issues/2)): same image and management plane,
mgmt `172.16.0.12`, linked to `core1`/`core2` `Ethernet6` only, MTU 1500 (a Cat9kv cannot do 9214).
It gives NetMapper IOS-XE routing outputs; it carries no transit, no VRF `gold`, no EVPN.

OSPF and BGP are **not** applied at boot: redo after every deploy.

| Step | On `core3`, as `admin` |
| ---- | ---------------------- |
| 1. License (BGP needs `network-advantage`) | `write memory`, `reload` |
| 2. Routing | send `configs/core3-routing.cfg` |

Seen on the first deploy (2026-12-30):

- First boot: `fed_vngwc` crash and self-reload (46 min to boot), then `CVAC-3-CONFIG_ERROR` (4 errors); `netconf-yang` was missing afterwards (now also set in `configs/core3.cfg`).
- `Gi1/0/1` stayed `notconnect` until `shutdown` / `no shutdown`.

## Gaps

| Area | EOS | IOS-XE on this image |
| ---- | --- | -------------------- |
| MAB / 802.1X | `campus-host2` authenticated by RADIUS | RADIUS requests from `sessmgrd` never leave `Gi0/0` (captured: no packet), MAB fails with `AAA Server Down`. `authentication open` keeps the port forwarding. `mab eap` is set but was never answered by a server |
| `test aaa group LAB-RADIUS` | - | Sends PAP without `Message-Authenticator`, silently dropped by FreeRADIUS (`require_message_authenticator = yes`) |
| `netmapper` local account | `network-operator`: no `configure` | No equivalent: plain privilege 15. TACACS+ still limits it to `show` and `terminal length/width`; the local fallback is unrestricted |
| gNMI | port `6030` | `gnxi server`, insecure, port `50052` |
| gNMI paths | interfaces, BGP, system | interfaces and `/system/memory/state`; no `/system/cpus`, no BGP (L2 switch) |
| eAPI | HTTPS `443` | none: RESTCONF (`443`) and NETCONF (`830`) |
| Management VRF | `default` | `Mgmt-vrf` |
| SNMP engineID | `80007571...` (Arista) | `8000000901AC10003E` (Cisco) |
| Syslog | RFC5424 | RFC5424 needs `logging trap syslog-format rfc5424`; message text starts with a literal `BOM` |
| `netconf`, `restconf` | - | set by the vrnetlab bootstrap, not by our file |

## Impact on the tooling

| Tool | Behaviour |
| ---- | --------- |
| NetMapper v0.6.1 | Logs in (SNMPv3, SSH), then `identity: unsupported / unknown_platform`. Not in `/v1/devices`; only a one-ended LLDP edge from `campus-leaf3`/`4` |
| Weathermap | Still the panel generated for cEOS: `campus-access2` links have no data, the node can show down (unused ports are down). Regenerating from NetMapper drops the node |
| Grafana throughput, ports table | work, interface names are `GigabitEthernet*` |
| gnmic | own target entry in `configs/gnmic/gnmic-config.yml` |
