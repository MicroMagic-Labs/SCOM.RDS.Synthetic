<p align="center"><img src="assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | Remote Desktop Services Synthetic Monitoring

> **Smarter monitoring. Less noise. More control.**

Independent community management pack for System Center Operations Manager (SCOM).

**Status:** pre-release development · **Source version:** 1.1.0.2

## Why this management pack exists

Healthy RDS components do not necessarily mean that a remote endpoint is reachable. Synthetic probes measure availability and latency from designated watcher computers without requiring interactive user sign-in.

## Design and features

Central discovery targets the All Management Servers Pool and creates watcher-to-endpoint pairs from four groups; self-tests are excluded. RDP tests TCP, negotiation and TLS; gateway and web probes perform anonymous HTTPS requests and collect timings and certificate information. This is not a full authenticated session, gateway tunnel or application launch. TCP, negotiation and TLS stage monitors are enabled but GenerateAlert is disabled by non-enforced overrides to reduce duplicate alerts; overall availability remains alerting. Default failure sample count is three; certificate thresholds are 30/7 days remaining.

## Default monitoring configuration

| Workflow type | Total | Enabled in source |
| --- | --- | --- |
| Rules | 14 | 14 |
| Unit monitors | 12 | 12 |
| Discoveries | 5 | 5 |

3 enabled monitors have alert generation disabled by default.

## Installation and configuration

Import native RDS dependencies. In Authoring > Groups, select direct Windows Computer objects for RDS Synthetic – Watcher Nodes and native RDS role instances for the Session Hosts, Gateways and Web Access destination groups. For sealed deployment, configure group population using supported separate overrides or an appropriate supported configuration mechanism; validate this during sealing tests (do not assume sealed groups are directly editable). Configure the Central SDK Run As profile as needed with least privilege and distribution to the relevant management servers. Default RDP port 3389; gateway HTTPS 443 /rpc/rpcproxy.dll (200,301,302,401,405); RD Web HTTPS 443 /RDWeb/Pages/en-US/login.aspx (200,301,302). Override destination, port, URL and expected status as appropriate. Central discovery runs every 900 seconds with a 2000-transaction limit. Allow discovery and probe intervals before checking the state and performance views.

Read the [administration guide](docs/Administration-Guide.md) for dependencies, individual workflow IDs, defaults, override parameters, tasks, views and limitations.

## Source and releases

- [Management pack XML](src/Custom.Windows.RemoteDesktopServices.Synthetic.Monitoring.xml) — development source, not a sealed release.
- [Release checklist](docs/RELEASE-CHECKLIST.md) — validation requirements.
- [Releases](https://github.com/MicroMagic-Labs/SCOM.RDS.Synthetic/releases) — no published sealed release yet.

The intended distribution model is a sealed MP with separate unsealed override MPs. Compatibility and upgrade validation are pending. Do not interpret this source version as a supported production release.

## Limitations

HTTP success indicates an expected response, not successful authentication or a usable desktop. Certificate state is monitored separately; HTTPS availability can succeed while certificate health is unhealthy. Unattempted stages or absent certificate samples may leave prior health unchanged. Large watcher/destination combinations increase probe load.

## Feedback

When reporting an issue, include the MP version, SCOM version/update rollup, target OS, effective workflow configuration, expected behaviour and actual behaviour. Remove identifying information and secrets from diagnostics before sharing.

## Licence

Distribution and licensing pending review.

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.
