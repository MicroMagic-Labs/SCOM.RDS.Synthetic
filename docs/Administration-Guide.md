# Remote Desktop Services Synthetic Monitoring — administration guide

**MicroMagic | Source version 1.1.0.2 | Pre-release**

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

## Dependencies

Versions referenced in the source manifest; not a tested compatibility matrix.

| Alias | Management pack ID | Referenced version |
| --- | --- | --- |
| Windows | `Microsoft.Windows.Library` | 6.1.7221.0 |
| System | `System.Library` | 6.1.7221.0 |
| Health | `System.Health.Library` | 6.1.7221.0 |
| SC | `Microsoft.SystemCenter.Library` | 6.1.7221.0 |
| DW | `Microsoft.SystemCenter.DataWarehouse.Library` | 6.1.7221.0 |
| Perf | `System.Performance.Library` | 6.1.7221.0 |
| SCIGL | `Microsoft.SystemCenter.InstanceGroup.Library` | 6.1.7221.0 |
| RDS | `Microsoft.Windows.Server.2016.RemoteDesktopServices` | 10.0.6.0 |
| RDSLibrary | `Microsoft.Windows.Server.RemoteDesktopServices.Library` | 10.0.6.0 |

## Workflow inventory

IDs below omit common prefix `Custom.Windows.RemoteDesktopServices.Synthetic.Monitoring.`. Enabled values reflect workflow definitions, not effective configuration after overrides.

### Rules (14)

| Display name | ID suffix | Target | Enabled | Key defaults |
| --- | --- | --- | --- | --- |
| TCP Connection Time (ms) - RDP | `Rule.RDP.TcpMs` | `RdpEndpoint` | Yes | IntervalSeconds=300 |
| RDP Negotiation Time (ms) - RDP | `Rule.RDP.NegotiationMs` | `RdpEndpoint` | Yes | IntervalSeconds=300 |
| TLS Handshake Time (ms) - RDP | `Rule.RDP.TlsMs` | `RdpEndpoint` | Yes | IntervalSeconds=300 |
| Total Transaction Time (ms) - RDP | `Rule.RDP.TotalMs` | `RdpEndpoint` | Yes | IntervalSeconds=300 |
| Transaction Success - RDP | `Rule.RDP.Success` | `RdpEndpoint` | Yes | IntervalSeconds=300 |
| Certificate Days Remaining - RDP | `Rule.RDP.CertificateDays` | `RdpEndpoint` | Yes | IntervalSeconds=300 |
| HTTPS Response Time (ms) - Gateway | `Rule.Gateway.HttpMs` | `GatewayEndpoint` | Yes | IntervalSeconds=300 |
| Total Transaction Time (ms) - Gateway | `Rule.Gateway.TotalMs` | `GatewayEndpoint` | Yes | IntervalSeconds=300 |
| Transaction Success - Gateway | `Rule.Gateway.Success` | `GatewayEndpoint` | Yes | IntervalSeconds=300 |
| Certificate Days Remaining - Gateway | `Rule.Gateway.CertificateDays` | `GatewayEndpoint` | Yes | IntervalSeconds=300 |
| HTTPS Response Time (ms) - Web | `Rule.Web.HttpMs` | `WebEndpoint` | Yes | IntervalSeconds=300 |
| Total Transaction Time (ms) - Web | `Rule.Web.TotalMs` | `WebEndpoint` | Yes | IntervalSeconds=300 |
| Transaction Success - Web | `Rule.Web.Success` | `WebEndpoint` | Yes | IntervalSeconds=300 |
| Certificate Days Remaining - Web | `Rule.Web.CertificateDays` | `WebEndpoint` | Yes | IntervalSeconds=300 |

### Unit monitors (12)

| Display name | ID suffix | Target | Enabled | Key defaults | Alert generation |
| --- | --- | --- | --- | --- | --- |
| RDP Synthetic Transaction Availability | `Monitor.Rdp.Availability` | `RdpEndpoint` | Yes | IntervalSeconds=300; FailureSamples=3 | Configured; requires enabled monitor |
| RDP TCP Port Availability | `Monitor.Rdp.Tcp` | `RdpEndpoint` | Yes | IntervalSeconds=300; FailureSamples=3 | Off (default override) |
| RDP Protocol Negotiation Availability | `Monitor.Rdp.Negotiation` | `RdpEndpoint` | Yes | IntervalSeconds=300; FailureSamples=3 | Off (default override) |
| RDP TLS Handshake Availability | `Monitor.Rdp.Tls` | `RdpEndpoint` | Yes | IntervalSeconds=300; FailureSamples=3 | Off (default override) |
| RDP Certificate Validity | `Monitor.Rdp.Certificate` | `RdpEndpoint` | Yes | IntervalSeconds=300; WarningDays=30; CriticalDays=7 | Configured; requires enabled monitor |
| RD Gateway HTTPS Availability | `Monitor.Gateway.Availability` | `GatewayEndpoint` | Yes | IntervalSeconds=300; FailureSamples=3 | Configured; requires enabled monitor |
| RD Gateway HTTPS Certificate Validity | `Monitor.Gateway.Certificate` | `GatewayEndpoint` | Yes | IntervalSeconds=300; WarningDays=30; CriticalDays=7 | Configured; requires enabled monitor |
| RD Web Access HTTPS Availability | `Monitor.Web.Availability` | `WebEndpoint` | Yes | IntervalSeconds=300; FailureSamples=3 | Configured; requires enabled monitor |
| RD Web Access HTTPS Certificate Validity | `Monitor.Web.Certificate` | `WebEndpoint` | Yes | IntervalSeconds=300; WarningDays=30; CriticalDays=7 | Configured; requires enabled monitor |
| Synthetic Transaction Execution Health | `Monitor.Execution` | `Endpoint` | Yes | IntervalSeconds=300; FailureSamples=3 | Configured; requires enabled monitor |
| Synthetic Transaction Discovery Health | `Monitor.Central.Discovery` | `SC!Microsoft.SystemCenter.AllManagementServersPool` | Yes | IntervalSeconds=900 | Configured; requires enabled monitor |
| Synthetic Watcher Configuration Health | `Monitor.Central.Configuration` | `SC!Microsoft.SystemCenter.AllManagementServersPool` | Yes | IntervalSeconds=900 | Configured; requires enabled monitor |

### Discoveries (5)

| Display name | ID suffix | Target | Enabled | Key defaults |
| --- | --- | --- | --- | --- |
| Populate RDS Synthetic – Watcher Nodes | `Group.Discovery.Watchers` | `Group.Watchers` | Yes | — |
| Populate RDS Synthetic – Session Hosts | `Group.Discovery.SessionHosts` | `Group.SessionHosts` | Yes | — |
| Populate RDS Synthetic – Gateways | `Group.Discovery.Gateways` | `Group.Gateways` | Yes | — |
| Populate RDS Synthetic – Web Access | `Group.Discovery.WebAccess` | `Group.WebAccess` | Yes | — |
| Discover RDS Synthetic Watcher and Endpoints (Central) | `Discover.CentralWatcherEndpoints` | `SC!Microsoft.SystemCenter.AllManagementServersPool` | Yes | IntervalSeconds=900 |

### Tasks and views

| Display name | ID suffix | Type |
| --- | --- | --- |
| RDP Synthetic Performance | `View.Performance.RDP` | View |
| RD Gateway HTTPS Performance | `View.Performance.Gateway` | View |
| RD Web Access HTTPS Performance | `View.Performance.Web` | View |
| RDP Synthetic State | `View.State.RDP` | View |
| RD Gateway Synthetic State | `View.State.Gateway` | View |
| RD Web Access Synthetic State | `View.State.Web` | View |
| RDS Synthetic Watcher State | `View.State.Watchers` | View |

## Overrideable parameters

Custom parameter declarations and literal workflow defaults. Target-derived values require effective configuration review. Standard Enabled and alert settings may also be available.

| Workflow ID suffix | Custom parameters / defaults |
| --- | --- |
| `Rule.RDP.TcpMs` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.RDP.NegotiationMs` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.RDP.TlsMs` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.RDP.TotalMs` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.RDP.Success` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.RDP.CertificateDays` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.Gateway.HttpMs` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.Gateway.TotalMs` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.Gateway.Success` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.Gateway.CertificateDays` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.Web.HttpMs` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.Web.TotalMs` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.Web.Success` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Rule.Web.CertificateDays` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML |
| `Monitor.Rdp.Availability` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `FailureSamples`=`3` |
| `Monitor.Rdp.Tcp` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `FailureSamples`=`3` |
| `Monitor.Rdp.Negotiation` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `FailureSamples`=`3` |
| `Monitor.Rdp.Tls` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `FailureSamples`=`3` |
| `Monitor.Rdp.Certificate` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `WarningDays`=`30`; `CriticalDays`=`7` |
| `Monitor.Gateway.Availability` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `FailureSamples`=`3` |
| `Monitor.Gateway.Certificate` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `WarningDays`=`30`; `CriticalDays`=`7` |
| `Monitor.Web.Availability` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `FailureSamples`=`3` |
| `Monitor.Web.Certificate` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `WarningDays`=`30`; `CriticalDays`=`7` |
| `Monitor.Execution` | `IntervalSeconds`=`300`; `TimeoutSeconds`=`90`; `NetworkTimeoutSeconds`=`15`; `Port`=target-derived / see XML; `Destination`=target-derived / see XML; `Url`=target-derived / see XML; `ExpectedStatus`=target-derived / see XML; `FailureSamples`=`3` |
| `Monitor.Central.Discovery` | `IntervalSeconds`=`900`; `TimeoutSeconds`=`180`; `MaxTransactions`=`2000` |
| `Monitor.Central.Configuration` | `IntervalSeconds`=`900`; `TimeoutSeconds`=`180`; `MaxTransactions`=`2000` |
| `Group.Discovery.Watchers` | No custom parameters identified; standard SCOM overrides may apply. |
| `Group.Discovery.SessionHosts` | No custom parameters identified; standard SCOM overrides may apply. |
| `Group.Discovery.Gateways` | No custom parameters identified; standard SCOM overrides may apply. |
| `Group.Discovery.WebAccess` | No custom parameters identified; standard SCOM overrides may apply. |
| `Discover.CentralWatcherEndpoints` | `IntervalSeconds`=`900`; `TimeoutSeconds`=`180`; `MaxTransactions`=`2000` |

## Upgrades and removal

Before upgrading, back up your overrides, check the dependencies and validate both a clean import and an in-place upgrade. Compatible releases will retain the MP and workflow IDs and sealing key. Bear in mind that removing an MP can remove discovered objects and interrupt monitoring history. If you're moving from an unsealed version to a sealed one, plan that as a separate migration rather than a routine upgrade.

See the [release checklist](RELEASE-CHECKLIST.md) for outstanding validation. No sealed binary or verified compatibility matrix has been published.

## A few things to bear in mind

An expected HTTP response doesn't necessarily mean someone can sign in or launch a desktop. Certificate health is tracked separately, so HTTPS availability can be healthy while a certificate is not. Stages that aren't attempted and missing certificate samples may leave the previous health state unchanged. Keep an eye on probe load as you add watchers and destinations.

## A note before you deploy

MicroMagic is a community project, shared in the hope that it makes life a little easier for other SCOM administrators. It is independently developed and is not an official Microsoft product or endorsed or supported by Microsoft.

The software and documentation are provided as-is, without warranties or guarantees of accuracy, reliability, fitness for a particular purpose or uninterrupted operation. Use them at your own risk. Please review the code and configuration, back up your overrides and test in a safe, non-production environment before deploying to production.

To the extent permitted by applicable law, MicroMagic and contributors accept no liability for loss, damage, downtime, missed alerts or other consequences arising from use of, or inability to use, the software or documentation. Nothing in this notice excludes liability that cannot lawfully be excluded. Community support is best-effort; there is no guaranteed response time or commitment to ongoing maintenance.

