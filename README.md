<p align="center"><img src="assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | Remote Desktop Services Synthetic Monitoring

> **Smarter monitoring. Less noise. More control.**

Independent community management pack for System Center Operations Manager (SCOM).

**Status:** pre-release development · **Source version:** 1.1.0.2

## Why this management pack exists

A server can be perfectly happy in SCOM while someone on the other end of a network connection can't reach it. That's where synthetic monitoring comes in.

This pack looks at RDS from a watcher's point of view, giving you an additional way to spot connectivity, protocol and certificate problems without signing in as a user.

## Design and features

- **RDP:** Checks TCP connectivity, protocol negotiation and TLS, with performance timings and certificate information.
- **RD Gateway and RD Web:** Use anonymous HTTPS probes to check expected responses, timings and certificates.
- **Watcher-based discovery:** The All Management Servers Pool builds watcher-to-endpoint pairs from four groups, leaving out self-tests.

The three RDP stage monitors (TCP, negotiation and TLS) are enabled, but their alerts are switched off using non-enforced overrides. You still get useful health information without three extra alerts for the same failed connection. Overall availability remains alerting.

By default, availability monitors require three failed samples, and certificate warnings and critical states use 30 and 7 days remaining. This is a connectivity check, not a complete authenticated RDP session, gateway tunnel or application launch.

## Default monitoring configuration

| Workflow type | Total | Enabled in source |
| --- | --- | --- |
| Rules | 14 | 14 |
| Unit monitors | 12 | 12 |
| Discoveries | 5 | 5 |

3 enabled monitors have alert generation disabled by default.

## Getting started

Start with the native RDS dependencies, then decide where you want to monitor from. In **Authoring > Groups**, the four groups are designed to hold direct Windows Computer objects for **Watcher Nodes** and native RDS role instances for **Session Hosts**, **Gateways** and **Web Access**.

For a sealed deployment, group membership must be configured through supported separate overrides or another supported configuration mechanism. This still needs to be validated during sealing; don't assume you can edit a sealed group directly. Configure the Central SDK Run As profile if needed, using least privilege and appropriate distribution to the management servers.

Here are the default endpoints the probes use:

| Endpoint | Port | Path | Expected HTTP codes |
| --- | ---: | --- | --- |
| RDP | 3389 | — | — |
| RD Gateway | 443 | `/rpc/rpcproxy.dll` | 200, 301, 302, 401, 405 |
| RD Web | 443 | `/RDWeb/Pages/en-US/login.aspx` | 200, 301, 302 |

You can override the destination, port, URL and expected status where needed. Central discovery runs every 900 seconds and has a 2,000-transaction limit. Start with a few watcher-to-endpoint pairs, give discovery and probes time to run, then explore the state and performance views before scaling up.

The [administration guide](docs/Administration-Guide.md) has the full list of dependencies, workflows, defaults, overrides, tasks and views, along with the finer technical details.

## Source and releases

- [Management pack XML](src/Custom.Windows.RemoteDesktopServices.Synthetic.Monitoring.xml) — development source, not a sealed release.
- [Release checklist](docs/RELEASE-CHECKLIST.md) — validation requirements.
- [Releases](https://github.com/MicroMagic-Labs/SCOM.RDS.Synthetic/releases) — no published sealed release yet.

The plan is to distribute sealed management packs, with your own settings kept in separate unsealed override MPs. For now, this is development source: compatibility and upgrade checks are still outstanding, and there is no supported production release.

## Limitations

An expected HTTP response doesn't necessarily mean someone can sign in or launch a desktop. Certificate health is tracked separately, so HTTPS availability can be healthy while a certificate is not. Stages that aren't attempted and missing certificate samples may leave the previous health state unchanged. Keep an eye on probe load as you add watchers and destinations.

## Feedback

Found a bug, spotted something that could be better, or have an idea for a useful addition? We'd love to hear from you. Open a GitHub issue with the MP version, SCOM version and update rollup, target OS, effective workflow configuration, and what you expected versus what actually happened. Please sanitise diagnostics before sharing them and leave out identifying information and secrets.

## A note before you deploy

MicroMagic is a community project, shared in the hope that it makes life a little easier for other SCOM administrators. It is independently developed and is not an official Microsoft product or endorsed or supported by Microsoft.

The software and documentation are provided as-is, without warranties or guarantees of accuracy, reliability, fitness for a particular purpose or uninterrupted operation. Use them at your own risk. Please review the code and configuration, back up your overrides and test in a safe, non-production environment before deploying to production.

To the extent permitted by applicable law, MicroMagic and contributors accept no liability for loss, damage, downtime, missed alerts or other consequences arising from use of, or inability to use, the software or documentation. Nothing in this notice excludes liability that cannot lawfully be excluded. Community support is best-effort; there is no guaranteed response time or commitment to ongoing maintenance.

## Licence

Distribution and licensing pending review.

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.
