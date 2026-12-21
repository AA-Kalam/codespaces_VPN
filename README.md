# IKEv2 VPN Endpoint Experiment in GitHub Codespaces

This repository documents a hands-on networking study: could a GitHub Codespace run strongSwan as an IKEv2/IPsec VPN endpoint that an Android client can reach?

The experiment intentionally tested the native VPN path—strongSwan, IKEv2, UDP 500/4500, certificates, EAP-MSCHAPv2, Linux forwarding, and NAT. It was not a test of SSH tunnels or a different VPN protocol.

## TL;DR

**The VPN daemon and local configuration started, but the client could not reach the Codespace.** strongSwan listened on UDP ports 500 and 4500, but a packet capture during the Android connection attempt recorded zero incoming packets. The Codespace had a private interface address (`10.0.10.170`); `20.192.21.54` was the observed outbound public IP and was not assigned to the Codespace interface.

This indicates that the tested setup did not provide a verified public UDP ingress path. The capture shows that packets did not reach the Codespace, but does not identify exactly which upstream network component prevented them. A public egress IP alone does not make a workload reachable from the internet.

For the detailed test evidence, phase-by-phase results, and explanation of the network path, see **[report.md](report.md)**.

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

The local daemon/configuration phases succeeded. The Android attempt failed, and the capture saw no incoming IKE packets. See [report.md](report.md) for phase statuses, outputs, caveats, and the practical alternative.

## Repository map

- [docs/report.md](docs/report.md) — experiment findings, network explanation, and results for all 11 phases.
- [docs/Master_Prompt.md](docs/Master_Prompt.md) — original experiment objective and phase checklist.
- [docs/File_navigation.md](docs/File_navigation.md) — notes about navigating the Codespace workspace.

## Security warning before publishing

**Do not publish this repository as-is.** The current Git-tracked `tmp/` artifacts include generated VPN private keys and a client credential file. Treat those credentials and keys as exposed:

1. Remove the sensitive artifacts from the repository and its Git history before publishing.
2. Generate a new CA/server identity and a new VPN password; do not reuse the existing ones.
3. If the repository or artifacts were already pushed somewhere, assume the secrets were disclosed. Deleting files in a later commit does not remove them from Git history.

Do not add private keys, passwords, or other credentials to the repository. Keep generated credentials in appropriately permissioned files outside Git.
