# IKEv2 VPN Endpoint Experiment in GitHub Codespaces

This repository documents a hands-on networking study: could a GitHub Codespace run strongSwan as an IKEv2/IPsec VPN endpoint that an Android client can reach?

The experiment intentionally tested the native VPN path—strongSwan, IKEv2, UDP 500/4500, certificates, EAP-MSCHAPv2, Linux forwarding, and NAT. It was not a test of SSH tunnels or a different VPN protocol.

## TL;DR

**The VPN daemon and local configuration started, but the client could not reach the Codespace.** strongSwan listened on UDP ports 500 and 4500, but a packet capture during the Android connection attempt recorded zero incoming packets. The Codespace had a private interface address (`10.0.10.170`); `20.192.21.54` was the observed outbound public IP and was not assigned to the Codespace interface.

This indicates that the tested setup did not provide a verified public UDP ingress path. The capture shows that packets did not reach the Codespace, but does not identify exactly which upstream network component prevented them. A public egress IP alone does not make a workload reachable from the internet.

For the detailed test evidence, phase-by-phase results, and explanation of the network path, see **[docs/report.md](docs/report.md)**.

## What this repository is for

Use the notes as a study record for:

- distinguishing outbound internet access from inbound reachability;
- understanding why a listening daemon and host firewall rules do not guarantee public access;
- observing the roles of IKEv2, UDP 500/4500, certificates, EAP authentication, XFRM, forwarding, and NAT;
- documenting the limits of a test and separating observed evidence from assumptions.

This is an experimental report, not a ready-to-run VPN deployment or a production security guide. No end-to-end VPN tunnel was established, so client authentication, XFRM tunnel operation, and VPN client traffic forwarding were not validated.

## Test outline

The experiment followed these phases:

1. Inspect the OS, user privileges, public egress address, route, forwarding, and XFRM state.
2. Check strongSwan and supporting packages, daemon state, and UDP listeners.
3. Generate and verify a CA and server certificate for the observed egress IP.
4. Configure IKEv2 with EAP-MSCHAPv2 and an address pool.
5. Enable IPv4 forwarding and configure idempotent NAT/forwarding rules.
6. Start strongSwan and verify the connection profile and listeners.
7. Export the CA certificate for clients.
8. Provide Android client setup guidance.
9. Provide Windows 11 setup guidance; Windows was not tested.
10. Capture UDP 500/4500 during an Android connection attempt.
11. Inspect host firewall rules and assess ingress evidence.

The local daemon/configuration phases succeeded. The Android attempt failed, and the capture saw no incoming IKE packets. See [docs/report.md](docs/report.md) for phase statuses, outputs, caveats, and the practical alternative.

## Repository map

The tree below lists the repository files and gives a short description of each. `tmp/` is a directory inside this repository, not the operating system's `/tmp`; it preserves artifacts from the Codespaces experiment.

```text
.
├── README.md                                      # Project purpose, result, and navigation
├── docs/
│   ├── Client_to_Server_Connection.md              # Android strongSwan profile instructions
│   ├── File_navigation.md                          # Notes and references about workspace navigation
│   ├── Master_Prompt.md                            # Original objective and 11-phase checklist
│   └── report.md                                   # Detailed findings and phase-by-phase results
└── tmp/                                            # Experimental artifacts and environment logs
    ├── .vpn-client-info.txt.swp                    # Editor swap file for client information; may contain credentials
    ├── codespaces_logs/
    │   └── 20261221_192707_17978812277320_VSCode.log # VS Code/Codespaces diagnostic log
    ├── containerd.log                              # Container runtime log
    ├── dockerd.log                                 # Docker daemon log
    ├── gitkraken/
    │   └── gitlens/
    │       ├── agents/
    │       │   └── gitlens-ipc-server-784-40131.json # GitLens agent IPC runtime metadata
    │       └── gitlens-ipc-server-784-40131.json    # GitLens IPC runtime metadata
    ├── sshd.log                                    # SSH daemon log
    ├── storage_version.txt                         # Codespaces storage metadata
    ├── vpn-ca-cert.cer                             # Exported CA certificate in DER format (public)
    ├── vpn-ca-cert.pem                             # CA certificate in PEM format (public)
    ├── vpn-ca-key.pem                              # CA private key (sensitive)
    ├── vpn-client-info.txt                         # VPN client credentials (sensitive)
    ├── vpn-server-cert.pem                         # VPN server certificate (public)
    └── vpn-server-key.pem                          # VPN server private key (sensitive)
```

### About the `tmp/` experiment artifacts

These files are retained as part of the study record. Certificates, keys, client instructions, and logs let readers understand what the experiment produced; they are not a complete or reusable deployment package. The private key files and client-info file contain secrets, while logs and editor/runtime metadata can contain environment-specific details.

**Keep the artifacts locally and sandboxed if they are useful for study,
