# Technitium DNS Server 15.6.2 — OPNsense / FreeBSD 15.1 deployment (November 2026)

> Unofficial local deployment record for the `setsor/DnsServer` fork. This does **not** claim a Technitium upstream code modification, a new official Technitium release, or a published binary package. It documents service integration with a separately built FreeBSD-native .NET runtime.

## Verified components

| Component | Deployment |
| --- | --- |
| Technitium DNS Server | 15.6.2 |
| .NET runtime | Microsoft.NETCore.App 10.0.15, FreeBSD amd64 |
| ASP.NET Core runtime | Microsoft.AspNetCore.App 10.0.15 |
| OS | OPNsense 26.7 / FreeBSD 15.1 amd64 |
| Runtime installation | `/opt/dotnet-10.0.15` |
| Application installation | `/opt/technitium/dns` |
| Service runner | `/usr/local/sbin/technitium-run` |
| rc.d service | `/usr/local/etc/rc.d/technitium` |
| Persistent application state | `/var/db/technitium` |

The runtime used here was built and verified separately from the FreeBSD 15 native .NET SDK 10.0.115 source build. See [the .NET build record](https://github.com/setsor/dotnet/blob/main/FREEBSD-NATIVE-10.0.115.md).

## Changes relative to previous local deployment

- Technitium was updated/deployed as **15.6.2**, using the versioned local **.NET 10.0.15** runtime rather than the previous `/opt/dotnet10/dotnet` path.
- Launch is controlled via an OPNsense-compatible FreeBSD rc.d service and separate runner; no startup script or configuration from the production machine is checked into this repository.
- Production persistent state is kept separate from application binaries under `/var/db/technitium`. This document contains no production database, DNS zones, user secrets, tokens, or API credentials.
- dnsdist remains the DNS front end on port 53, and Technitium listens on dedicated loopback backend ports.

These changes are **deployment/configuration integration**, not a claim that the Technitium upstream source was patched.

## Deployment validation recorded

The November deployment reported:

- native FreeBSD runtime smoke test passed ICU/globalization, SHA-256, RSA and executable startup;
- `service technitium stop` / `start` / `status` checks passed on the target;
- web management service on the configured loopback interface returned HTTP **200** on its local management endpoint;
- direct DNS lookups to Technitium's ordinary backend listener returned **NOERROR**;
- dnsdist → Technitium DNS path returned **NOERROR** after service and package changes;
- dnsdist's downstream configuration included `useProxyProtocol = true`, with the dedicated Technitium PROXY-aware backend listener;
- later dnsdist migration preserved Technitium's running process without restarting it.

The tested topology included Technitium's localhost DNS listeners **8053** (ordinary direct DNS) and **8054** (PROXY-aware backend). Querying a PROXY-only listener with a normal DNS client is **not** an appropriate PROXY-protocol verification. The original client-IP propagation was not independently demonstrated in the recorded tests.

## Upgrade principles and rollback

1. Back up persistent Technitium data and current service configuration with ownership/permissions preserved. Verify a restore archive independently.
2. Install the new .NET runtime in a separate, versioned directory; verify cryptography, globalization, native dependencies and permissions before switching the service runner.
3. Preserve the previous service wrapper and runtime until the new service starts and answers DNS queries.
4. Stop only the Technitium service for its application/runtime change; leave unrelated services unchanged.
5. Validate web management reachability, ordinary DNS backend, dnsdist forwarding and service restart. Confirm upstream/downstream ports and PROXY-protocol expectations.
6. For rollback, stop Technitium, restore the known-good application/runtime configuration and data only when required, then restart and test DNS. Avoid replacing databases with stale backups without confirming data compatibility.

The previous runtime artifacts were archived separately and validated in the local environment before the older installation directories were cleaned. This note does not expose the private archive location or imply a public downloadable rollback artifact.

## Source provenance and boundaries

- Upstream project: [TechnitiumSoftware/DnsServer](https://github.com/TechnitiumSoftware/DnsServer)
- Community fork: [setsor/DnsServer](https://github.com/setsor/DnsServer)
- Native .NET build notes: [setsor/dotnet](https://github.com/setsor/dotnet/blob/main/FREEBSD-NATIVE-10.0.115.md)
- DNS front-end build and migration notes: [setsor/dnsdist-opnsense](https://github.com/setsor/dnsdist-opnsense/blob/main/POUDRIERE-MIGRATION-2026-11.md)

Do not claim that this local integration validates all encrypted DNS protocols, sustained traffic load, DNSSEC scenarios, high availability or the correctness of PROXY client-address propagation. Source-level modifications, if any, should be documented from a verified diff against a known upstream commit before proposing a pull request.

**Security:** Do not commit local DNS zones, admin credentials, tokens, passwords, certificates, private keys, raw configuration files or internal addressing.
