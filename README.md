# Distribution depots: share stock data, not branch access

Two depots need the central stock page. Neither should initiate traffic to the other depot. R1 knows both return paths, but ACLs 102 and 103 accept only each branch’s HTTP traffic to SRV1 on the corresponding ingress link.

**Observed outcome.** Both PCs loaded `netlab-09-SRV1`. Each branch router reached its local PC. All four echoes in each inter-depot direction failed and the corresponding hub deny counter increased. The same checks passed on reopen.

[Cisco’s regional hub and branch case study](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/SDWAN/Cisco_SDWAN_Case_Study_Large_Global_WAN.html) motivates the topology. This scaled version uses static routes and IOS ACLs, not an SD-WAN controller.

## Reading the topology

![The left and right columns are R2/PC1 and R3/PC2. The middle column is the R1 hub and stock server. Spokes use defaults toward the hub.](evidence/topology.png)

The left and right columns are R2/PC1 and R3/PC2. The middle column is the R1 hub and stock server. Spokes use defaults toward the hub.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0 10.9.250.1/30; G0/1 10.9.250.5/30; G0/2 10.9.10.1/24 | — |
| R2 | G0/0 10.9.250.2/30; G0/1 10.9.20.1/24 | — |
| R3 | G0/0 10.9.250.6/30; G0/1 10.9.30.1/24 | — |
| SRV1 | F0 10.9.10.10/24 | 10.9.10.1 |
| PC1 | F0 10.9.20.11/24 | 10.9.20.1 |
| PC2 | F0 10.9.30.11/24 | 10.9.30.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | R2 G0/0 | cross |
| R1 G0/1 | R3 G0/0 | cross |
| R1 G0/2 | SW1 G0/1 | straight |
| SW1 F0/1 | SRV1 F0 | straight |
| R2 G0/1 | SW2 G0/1 | straight |
| SW2 F0/1 | PC1 F0 | straight |
| R3 G0/1 | SW3 G0/1 | straight |
| SW3 F0/1 | PC2 F0 | straight |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/) with Terraform 1.13.5 on PATH. Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. The provider-free IPAM module reads the same intent and calculates prefixes with [cidrsubnet](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet); the builder reads them through Terraform console. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (9 devices, 8 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-09-SRV1</body></html>"}}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports. Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_read_acl {"device":"R1"}
pt_read_routes {"device":"R1"}
pt_read_routes {"device":"R2"}
pt_web_browser {"device":"PC1","url":"http://10.9.10.10","timeout":10}
pt_verify_connectivity {"from_device":"R2","to_ip":"10.9.20.11"}
pt_read_routes {"device":"R3"}
pt_web_browser {"device":"PC2","url":"http://10.9.10.10","timeout":10}
pt_verify_connectivity {"from_device":"R3","to_ip":"10.9.30.11"}
pt_cli {"device":"R1","commands":["enable","show access-lists"]}
pt_verify_connectivity {"from_device":"PC1","to_ip":"10.9.30.11"}
pt_verify_connectivity {"from_device":"PC2","to_ip":"10.9.20.11"}
```

Confirm the return routes and both ACL bindings. Read `show access-lists` before and after each denied ping. Check that each PC responds to its own router; this separates enforced isolation from a disconnected endpoint.

### Rebuild the editable diagram

The saved project already distinguishes both depots, the stock-service hub and the permitted and blocked paths. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. Revise the annotations when changing addresses or policies.

Layout inspiration: [role separation in a campus diagram](https://github.com/dretcanu/enterprise-campus-network-design/blob/HEAD/diagrams/enterprise-topology.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, R2, R3, SW1, SW2, SW3. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-09-depot-wan")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. HTTP is a synthetic stock lookup, not a secure inventory API. The hub is a single point of failure.
