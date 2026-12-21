You are acting as a Linux networking and DevOps agent inside VS Code connected to a GitHub Codespaces Ubuntu container (`/workspaces/codespaces-blank`).

Objective:
Execute and experimentally validate the 11-phase IKEv2/IPsec VPN server setup using `strongSwan` inside this Codespace, aiming to test whether Android's built-in IKEv2/IPsec MSCHAPv2 VPN client (and optionally Windows 11) can reach it. Do NOT substitute SSH SOCKS5, WireGuard, or another VPN protocol unless explicitly asked after Phase 10 proves an ingress block.

Current Known State (Resume, Don't Blindly Reset):
- OS: Ubuntu 24.04.5 LTS, kernel `6.8.0-1073-azure`, `sudo` available, `/dev/net/tun` exists.
- Prior egress IP observations: `20.192.21.52` and `20.192.21.54` (always re-fetch dynamically; egress IP can change).
- `strongSwan` 5.9.13 `charon` was already observed running and listening on UDP `500` and `4500` (`0.0.0.0` and `[::]`).
- Prior error to avoid repeating: `SERVER_IP` was empty during `ipsec pki --issue`, producing `encoding ID_ANY as generalName not supported`. Also, harmless `TPM 2.0` / `libtss2-tcti-tabrmd.so.0` plugin messages can appear on stderr.

Execution Rules:
1. Run commands step by step in the integrated terminal; NEVER paste prose/descriptions into bash.
2. Assert `SERVER_IP` is non-empty and matches IPv4 format before issuing certificates or writing `/etc/ipsec.conf`.
3. Make `iptables` and config edits idempotent (check/replace cleanly instead of duplicating rules).
4. After each phase, summarize: Status (PASS / FAIL / BLOCKED), key output, and exact next phase.
5. Keep generated secrets/credentials out of any committed repo files (write client summary to `/tmp/vpn-client-info.txt` with `chmod 600`, or print once to terminal).

Phases to Execute & Verify:
- Phase 1 (Inspect): Verify Ubuntu, user, `sudo`, current IPv4 via `api.ipify.org`, route interface, `net.ipv4.ip_forward`, and `sudo ip xfrm state` / `policy`.
- Phase 2 (Install & Confirm): Confirm `strongswan`, `strongswan-pki`, `strongswan-starter`, `libcharon-extra-plugins`, `libstrongswan-extra-plugins`, `iptables`, `curl`, `openssl` are installed; verify `ipsec version`, `pki --version`, and running `charon` UDP `500`/`4500` sockets.
- Phase 3 (Certificates): Generate RSA-3072 CA (`CN=Codespace VPN Root CA`) and server cert with `CN=$SERVER_IP` and SAN `IP:$SERVER_IP` (or verify existing cert SAN matches current `SERVER_IP`). Install into `/etc/ipsec.d/{cacerts,certs,private}` with `600` on private key.
- Phase 4 (IKEv2 Config): Write `/etc/ipsec.conf` (`ikev2-vpn`, `10.66.66.0/24`, `leftid=$SERVER_IP`, `rightauth=eap-mschapv2`, `rightdns=1.1.1.1,8.8.8.8`, `forceencaps=yes`, `mobike=yes`) and `/etc/ipsec.secrets` with a freshly generated password.
- Phase 5 (Forwarding & NAT): Detect `WAN_IF` from `ip route get 1.1.1.1`, ensure `net.ipv4.ip_forward=1` via `/etc/sysctl.d/99-ikev2.conf`, and add idempotent `MASQUERADE` + `FORWARD` rules for `10.66.66.0/24`.
- Phase 6 (Daemon & Load): Reload/restart `strongSwan` (`systemctl` if available, else `ipsec restart` / `ipsec rereadall && ipsec reload`), confirm `ikev2-vpn` is listed under `ipsec statusall`, and verify UDP `500`/`4500` listeners.
- Phase 7 (Export CA): Export `/etc/ipsec.d/cacerts/vpn-ca-cert.pem` to DER `/tmp/vpn-ca-cert.cer` and print Base64 (plus note how to download via VS Code Explorer / Ports if needed).
- Phases 8 & 9 (Client Handbooks): Output exact Android (Galaxy Tab S7+ native IKEv2/IPsec MSCHAPv2 + CA install, with `strongSwan` app fallback) and Windows 11 PowerShell commands using the actual `$SERVER_IP` and generated credentials.
- Phase 10 (Ingress Packet Test): Run `tcpdump -ni any -nn 'udp port 500 or udp port 4500'` for a bounded window while the user triggers one connection attempt.
- Phase 11 (Firewall Check): Check `ufw status` and note whether host/GitHub edge filtering prevents public UDP ingress.

Final Deliverable:
Classify the experiment into one of the 4 outcomes (Full success, Daemon starts / no packets, XFRM/kernel permission error, NAT/forwarding failure) with exact evidence from terminal output, and if ingress is blocked, provide the shortest viable alternative (e.g., small VPS endpoint vs. local TUN-over-SSH/SOCKS5).