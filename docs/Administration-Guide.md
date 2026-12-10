# Remote Desktop Services Synthetic Monitoring — administration guide

**MicroMagic | Source version 1.2.0.0 | Pre-release**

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
| Engine discovery | 1 | 1 |
| Configuration group discoveries | 4 | 4 |

Three enabled monitors have alert generation disabled by default. The configuration pack starts with an empty watcher group, so endpoint probes do not run until you opt in.

## Two management packs, one monitoring solution

The monitoring engine and the groups now live in separate packs. That means you can add or remove a watcher without changing the monitoring code, and future compatible upgrades to the sealed engine can leave your local group configuration alone.

| Pack | Version | How it is used |
| --- | --- | --- |
| Remote Desktop Services Synthetic Monitoring | 1.2.0.0 | Monitoring engine; intended to be sealed (.mp) |
| RDS Synthetic Monitoring - Configuration | 1.0.0.0 | Required, editable group configuration (.xml); **keep unsealed** |

The engine finds the four configuration groups by their internal class IDs using the SCOM SDK. It deliberately has no manifest reference to the unsealed pack. Creating new groups with matching display names will not work. Import the supplied configuration XML rather than creating the groups manually.

## Getting started

1. Import the native RDS prerequisites and allow role discovery to complete. Import the supplied unsealed Configuration MP first, followed by the monitoring engine. For development testing, the engine source XML can be used; the sealed binary is not yet available. Never import both forms of the same engine into the same management group.
2. In the SCOM console, open **Authoring > Groups** and locate the four supplied groups. Right-click a group, choose **Properties**, and use **Explicit Members** to add individual objects or **Dynamic Members** to review the membership rules. Use **Excluded Members** to narrow coverage. Save changes in the existing Configuration MP; do not create a second group with the same name.
3. Configure the destination groups before adding watchers. They start with all discovered native RDS roles, so narrow them if you only want a subset.
4. Add one suitable watcher to begin with. It needs network access to the chosen endpoints. Configure the **RDS Synthetic Central SDK Read Account** Run As profile if required, with SDK read access to groups, roles and agent inventory, distributed only to eligible management servers.
5. Open **View Group Members** for each group and check the results. Nested groups are not expanded: the engine expects direct members. All destinations must resolve to agent-managed Windows computers. Self-tests are excluded.
6. Allow group membership to settle, then allow the central discovery interval (900 seconds by default) and subsequent agent probe cycles (300 seconds by default). Start small before increasing coverage.

| Group name in SCOM | What belongs in it | Starting membership |
| --- | --- | --- |
| RDS Synthetic – Watcher Nodes | Direct Windows Computer objects: agent-managed computers or management servers | Empty |
| RDS Synthetic – Session Hosts | Native RD Session Host role objects, or explicitly selected agent-managed Windows Computer objects | All discovered native session host roles |
| RDS Synthetic – Gateways | Native RD Gateway role objects, or explicitly selected agent-managed Windows Computer objects | All discovered native gateway roles |
| RDS Synthetic – Web Access | Native RD Web Access role objects, or explicitly selected agent-managed Windows Computer objects | All discovered native web roles |

An empty watcher group is intentional: no transactions are created. Once you add watchers, the engine builds the watcher-to-destination combinations. If the configuration MP or a required group is missing, discovery reports an error rather than publishing an empty snapshot. The default transaction limit is 2,000.

| Endpoint | Port | Path | Expected HTTP codes |
| --- | ---: | --- | --- |
| RDP | 3389 | — | — |
| RD Gateway | 443 | `/rpc/rpcproxy.dll` | 200, 301, 302, 401, 405 |
| RD Web | 443 | `/RDWeb/Pages/en-US/login.aspx` | 200, 301, 302 |

You can override destination, port, URL and expected status where appropriate. In a sealed deployment, keep overrides for the engine in a local unsealed override pack. If an override needs to target one of the unsealed configuration groups, save it in that same Configuration MP rather than referencing it from another unsealed MP. For workflow tuning, prefer endpoint class or instance overrides where appropriate.

See the [configuration guide](Configuration-Guide.md) for troubleshooting, migration and day-to-day administration.

## Dependencies

Versions referenced in the monitoring engine manifest; not a tested compatibility matrix. The Configuration MP has separate references listed below.

| Alias | Management pack ID | Referenced version |
| --- | --- | --- |
| Windows | `Microsoft.Windows.Library` | 6.1.7221.0 |
| System | `System.Library` | 6.1.7221.0 |
| Health | `System.Health.Library` | 6.1.7221.0 |
| SC | `Microsoft.SystemCenter.Library` | 6.1.7221.0 |
| DW | `Microsoft.SystemCenter.DataWarehouse.Library` | 6.1.7221.0 |
| Perf | `System.Performance.Library` | 6.1.7221.0 |

### Configuration MP dependencies

| Alias | Management pack ID | Referenced version |
| --- | --- | --- |
| Windows | Microsoft.Windows.Library | 6.1.7221.0 |
| System | System.Library | 6.1.7221.0 |
| SC | Microsoft.SystemCenter.Library | 6.1.7221.0 |
| SCIGL | Microsoft.SystemCenter.InstanceGroup.Library | 6.1.7221.0 |
| RDS | Microsoft.Windows.Server.2016.RemoteDesktopServices | 10.0.6.0 |
| RDSLibrary | Microsoft.Windows.Server.RemoteDesktopServices.Library | 10.0.6.0 |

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

### Engine discovery (1)

| Display name | ID suffix | Target | Enabled | Key defaults |
| --- | --- | --- | --- | --- |
| Discover RDS Synthetic Watcher and Endpoints (Central) | `Discover.CentralWatcherEndpoints` | `SC!Microsoft.SystemCenter.AllManagementServersPool` | Yes | IntervalSeconds=900 |

### Configuration group discoveries (4)

These are in the unsealed Configuration MP, not in the engine. Their ID prefix is `MicroMagic.SCOM.RDS.Synthetic.Configuration.`.

| Discovery ID suffix | Target group ID suffix | Enabled |
| --- | --- | --- |
| Group.Discovery.Watchers | Group.Watchers | Yes |
| Group.Discovery.SessionHosts | Group.SessionHosts | Yes |
| Group.Discovery.Gateways | Group.Gateways | Yes |
| Group.Discovery.WebAccess | Group.WebAccess | Yes |

Membership is edited in the SCOM console rather than by changing the engine XML.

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
| `Discover.CentralWatcherEndpoints` | `IntervalSeconds`=`900`; `TimeoutSeconds`=`180`; `MaxTransactions`=`2000` |

## Upgrades and removal

For compatible sealed-engine upgrades, check dependencies and import only the newer sealed engine. Keep the existing unsealed Configuration MP and local override MPs installed; no export or reimport is required. Leave the existing configured XML in place; importing a pristine configuration file could overwrite membership. Preserve the engine identity, existing workflow IDs and sealing key.

Moving from the old all-in-one 1.1.0.2 layout is a separate migration, not a routine upgrade. The four old group classes and population discoveries have been replaced with new configuration-owned IDs. Export the old MP and record group members, dynamic rules, exclusions and overrides before removing it. Follow the [migration instructions](Configuration-Guide.md#migrating-from-1102). Removing an MP may interrupt monitoring and historical performance continuity.

No sealed binary or verified compatibility matrix has been published. See the [release checklist](RELEASE-CHECKLIST.md).

## A few things to bear in mind

An expected HTTP response doesn't necessarily mean someone can sign in or launch a desktop. Certificate health is tracked separately, so HTTPS availability can be healthy while a certificate is not. Stages that aren't attempted and missing certificate samples may leave the previous health state unchanged. Keep an eye on probe load as you add watchers and destinations.

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.
