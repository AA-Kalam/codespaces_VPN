# Why GitHub Codespaces was not a usable VPN endpoint in this test

## Short answer

The VPN software started inside the Codespace, but the client’s IKEv2 traffic never reached it. The test recorded **zero inbound packets** during the connection attempt. The Codespace had a private address (`10.0.10.170`); the public IPv4 address observed for outbound traffic (`20.192.21.54`) was not assigned to its network interface. That means `20.192.21.54` was an observed egress/NAT address, not a public address directly bound to the VPN server.

For a connection to work, the packet path must be:

`Android client → public address on UDP 500/4500 → provider edge/NAT forwarding → Codespace private interface → strongSwan`

In this test, strongSwan was listening on UDP 500 and 4500, but **zero packets arrived at the Codespace during the client attempt**. The host INPUT policy was ACCEPT and UFW was absent. The observed failure is therefore before the VPN daemon could negotiate IKE or check the certificate and EAP credentials. A process listening inside the container cannot create the missing public route or NAT mapping.

The capture does not prove which upstream component dropped or failed to route the packets. It establishes that they were not visible at the Codespace interface during the test; the exact cause could be provider-edge ingress policy/routing or another part of the path. So the careful conclusion is that this Codespace setup did not provide a verified, reachable public UDP endpoint—not that every possible Codespace configuration is categorically incapable of hosting a VPN.

## What the test showed

- strongSwan started and listened on UDP ports **500 and 4500**.
- The server’s interface had a private address; the observed public egress address was not a local interface address.
- During the bounded packet capture while the client tried to connect, **no UDP 500/4500 packets arrived**.
- The VPN had no active security associations. Host-side firewall checks did not show a rule blocking the attempted ingress.

Taken together, this is strong evidence that the IKEv2 packets did not reach the Codespace. A public outbound IP is not, by itself, a public inbound address: a provider’s NAT or edge must also route incoming connections to the workload.

## Why port forwarding does not solve this VPN connection

Codespaces port forwarding is designed to expose development services. GitHub documents it as forwarding **TCP** ports, commonly through a `*.app.github.dev` URL using HTTP or HTTPS. IKEv2/IPsec clients need direct **UDP** reachability on ports 500 and 4500; when NAT traversal is used, IPsec traffic is carried over UDP 4500. An HTTPS/TCP development-port URL is not a transparent UDP/IPsec endpoint, so forwarding a Codespaces port does not provide the network path this client needs.

The port-forwarding feature is useful for previewing a web app or accessing a TCP development service; it is not equivalent to assigning the Codespace a public IP with arbitrary inbound protocols.

## Other reasons it is a poor always-on endpoint

Even aside from the observed ingress failure, Codespaces is a development environment with a managed lifecycle:

- Codespaces stop after an idle timeout (30 minutes by default, configurable up to 4 hours).
- Each Codespace has a maximum lifetime of 12 hours, even if it is active.
- Stopping the Codespace stops its processes.

Those limits make it unsuitable as a dependable, continuously available VPN gateway.

## Conclusion and practical alternative

In this experiment, configuring Linux forwarding, NAT, certificates, and a listening VPN service inside the Codespace could not make the provider’s external network route UDP traffic to it. The failure was at the inbound network path. This conclusion is about the tested Codespace setup; it does not mean that VPN software can never run in a Codespace under any different network arrangement.

For a normal IKEv2 endpoint, use a VPS or other host that provides a stable, reachable public IP and permits inbound UDP 500/4500. Configure its cloud firewall and host firewall accordingly. That gives the VPN server the public ingress and persistent runtime that the Codespace test lacked.

## References

- [GitHub Docs: Forwarding ports in your codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/forwarding-ports-in-your-codespace) — describes forwarded TCP ports and their development-service URLs.
- [GitHub Docs: Setting your timeout period for GitHub Codespaces](https://docs.github.com/en/codespaces/setting-your-user-preferences/setting-your-timeout-period-for-github-codespaces) — documents idle timeouts and the maximum Codespace lifetime.
- [GitHub Docs: Understanding the codespace lifecycle](https://docs.github.com/en/codespaces/about-codespaces/understanding-the-codespace-lifecycle) — explains that stopping a Codespace stops its running processes.

## Test phases and results

The following records the 11-phase experiment performed in this Codespace. “Pass” means the local setup/check succeeded; it does not mean a client tunnel was established.

1. **Inspect — PASS.** Confirmed Ubuntu 24.04.5, user `codespace`, working `sudo`, public egress IPv4 `20.192.21.54`, route via `eth0` with private source address `10.0.10.170`, and `net.ipv4.ip_forward=1`. Initial XFRM state and policy were empty.
2. **Install and confirm — PASS, with caveats.** All requested packages were already installed; strongSwan and the PKI tool reported version 5.9.13. This PKI build does not support `pki --version`, so its version was confirmed through its help output instead. `charon` was not initially running and no UDP 500/4500 listeners existed at this point.
3. **Certificates — PASS.** The previous server certificate had an empty CN/SAN and the CA private key was missing, so a new RSA-3072 CA and server key/certificate were generated. OpenSSL verified the CA chain, server identity `CN=20.192.21.54`, IP SAN `20.192.21.54`, and mode `600` on private keys.
4. **IKEv2 configuration — PASS.** Wrote `ikev2-vpn` for IKEv2 with server-certificate authentication, EAP-MSCHAPv2, address pool `10.66.66.0/24`, DNS `1.1.1.1,8.8.8.8`, forced UDP encapsulation, and MOBIKE. Generated a fresh user password; `/etc/ipsec.secrets` and `/tmp/vpn-client-info.txt` were mode `600`.
5. **Forwarding and NAT — PASS for configuration.** Persisted IPv4 forwarding and added idempotent MASQUERADE and bidirectional VPN forwarding rules for `10.66.66.0/24` via `eth0`. The rules were present, but their counters remained zero because no client tunnel formed.
6. **Daemon and load — PASS.** systemd was not running in the container, so started strongSwan with `ipsec restart`. `ipsec statusall` listed `ikev2-vpn` and its address pool; `charon` listened on UDP 500 and 4500 on IPv4 and IPv6.
7. **Export CA — PASS.** Exported the CA to DER at `/tmp/vpn-ca-cert.cer`, checked its identity and SHA-256 fingerprint, and printed its Base64 form for transfer.
8. **Android client instructions — PROVIDED; connection FAILED.** Supplied the strongSwan Android app profile fields (IKEv2 EAP, server address, username/password, CA, and server identity). The user attempted to connect and reported failure.
9. **Windows 11 instructions — PROVIDED; NOT TESTED.** Supplied PowerShell instructions to import the CA and create an IKEv2/EAP VPN profile. No Windows connection attempt was reported.
10. **Ingress packet test — FAIL to receive packets.** Ran a bounded `tcpdump` capture for UDP 500/4500 during the reported Android attempt. It recorded `0 packets captured`, `0 packets received by filter`, and `0 packets dropped by kernel`. An earlier capture also saw zero packets but expired before an attempt was reported.
11. **Firewall check — PASS for inspection; upstream reachability unresolved.** UFW was not installed, iptables INPUT policy was ACCEPT, and the nftables ruleset was empty. The VPN-specific forwarding rules were present; no packets reached them. These checks do not identify which upstream network component prevented ingress.

**Overall:** The daemon and local configuration started successfully, but the client packets were not observed at the Codespace, so no IKE negotiation, authentication, XFRM tunnel, or end-to-end NAT/forwarding traffic could be validated. The experiment therefore supports an unreachable-ingress diagnosis for this setup, not a claim that the VPN would work if packets reached the daemon.
