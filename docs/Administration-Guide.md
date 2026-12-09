# Remote Desktop Services Synthetic Monitoring — administration guide

**MicroMagic | Source version 1.1.0.2 | Pre-release**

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

Keep MP and workflow IDs and the sealing key stable across compatible releases. Back up overrides, confirm dependencies, and validate clean import and in-place upgrade. Removing the MP can remove discovered objects and interrupt monitoring history. Plan a separate migration when moving from unsealed to sealed.

See the [release checklist](RELEASE-CHECKLIST.md) for outstanding validation. No sealed binary or verified compatibility matrix has been published.
