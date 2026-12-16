<p align="center"><img src="https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.RDS.Synthetic/2eccba563b0fcb877668cf2679a068da0faf7199/assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | SCOM RDS Synthetic Monitoring Management Pack

> **Smarter monitoring. Less noise. More control.**

Free Remote Desktop Services (RDS) synthetic monitoring for Microsoft System Center Operations Manager (SCOM). Monitor RDP connectivity and TLS negotiation, RD Gateway and RD Web HTTPS availability, response times and certificate health from nominated watcher nodes, without performing an authenticated user sign-in.

**[⬇ Download the sealed management pack and PDF guide (ZIP)](https://github.com/MicroMagic-Labs/SCOM.RDS.Synthetic/releases/download/v1.2.0.0/Windows.RemoteDesktopServices.Synthetic.Monitoring-1.2.0.0.zip)** Includes the required unsealed configuration XML.

[Download the sealed management pack only (.mp)](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.RDS.Synthetic/main/Windows.RemoteDesktopServices.Synthetic.Monitoring.mp) · [Required configuration XML](Windows.RemoteDesktopServices.Synthetic.Configuration.xml) — import the configuration first on a new installation.

**Release version:** 1.2.0.0

## Why this management pack exists

A server can be perfectly happy in SCOM while someone on the other end of a network connection can't reach it. That's where synthetic monitoring comes in.

This pack looks at RDS from a watcher's point of view, giving you an additional way to spot connectivity, protocol and certificate problems without signing in as a user.

## Design and features

- **RDP:** Checks TCP connectivity, protocol negotiation and TLS, with performance timings and certificate information.
- **RD Gateway and RD Web:** Use anonymous HTTPS probes to check expected responses, timings and certificates.
- **Watcher-based discovery:** The All Management Servers Pool builds watcher-to-endpoint pairs from four groups, leaving out self-tests.

The three RDP stage monitors (TCP, negotiation and TLS) are enabled, but their alerts are switched off using non-enforced overrides. You still get useful health information without three extra alerts for the same failed connection. Overall availability remains alerting.

By default, availability monitors require three failed samples, and certificate warnings and critical states use 30 and 7 days remaining. This is a connectivity check, not a complete authenticated RDP session, gateway tunnel or application launch.

## Screenshots and monitoring examples

### Finding the RDS views

In **Monitoring**, expand **RDS Synthetic Monitoring**. Open a state view to check endpoint or watcher health, or a performance view to see how timings change over time.

<img src="https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.RDS.Synthetic/2eccba563b0fcb877668cf2679a068da0faf7199/assets/screenshots/monitoring-views.png" width="289" alt="SCOM navigation tree showing RD Gateway, RD Web Access, RDP and watcher views">

### RD Web Access HTTPS performance

The yellow line shows HTTPS response time in milliseconds. It peaks at about 215 ms at 17:20. The blue line uses the same axis but measures days until the certificate expires.

![RD Web Access HTTPS response time, total transaction time, transaction success and certificate days remaining](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.RDS.Synthetic/2eccba563b0fcb877668cf2679a068da0faf7199/assets/screenshots/rd-web-https.png)

### RDP synthetic performance

Compare the total transaction time in red with the TLS handshake time in blue. At 17:50, the transaction took about 34 ms, including about 9 ms for the TLS handshake.

![RDP synthetic transaction timings and success over a 55-minute period](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.RDS.Synthetic/2eccba563b0fcb877668cf2679a068da0faf7199/assets/screenshots/rdp-synthetic.png)

## Changelog

| Version | Date | Change type | What changed |
| --- | --- | --- | --- |
| 1.2.0.0 | 10 Dec 2026 | Sealed release | Published the sealed monitoring engine with a separate, editable configuration pack (1.0.0.0). Import the configuration first. |
| 1.2.0.0 | 9 Dec 2026 | Discovery | Moved four groups into the configuration pack. Discovery now distinguishes a missing group from an intentionally empty watcher group. |
| 1.1.0.2 | 9 Dec 2026 | Earlier design | One unsealed pack held both the probes and the groups. Moving to the two-pack design requires migration. |

## Default monitoring configuration

| Workflow type | Total | Enabled by default |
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
| Remote Desktop Services Synthetic Monitoring | 1.2.0.0 | Monitoring engine; sealed (.mp) |
| RDS Synthetic Monitoring - Configuration | 1.0.0.0 | Required, editable group configuration (.xml); **keep unsealed** |

The engine finds the four configuration groups by their internal class IDs using the SCOM SDK. It deliberately has no manifest reference to the unsealed pack. Creating new groups with matching display names will not work. Import the supplied configuration XML rather than creating the groups manually.

## Getting started

1. Import the native RDS prerequisites and allow role discovery to complete. Import the supplied unsealed Configuration MP first, followed by the monitoring engine. Use the sealed engine from the release ZIP.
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

The [operational setup guide](#configuration-guide) walks through membership, validation, upgrades and troubleshooting. The [administration guide (PDF)](MicroMagic_RDS_Synthetic_1.2.0.0.pdf) covers workflow details and overrides.

## Downloads and releases

- [Required unsealed Configuration MP](Windows.RemoteDesktopServices.Synthetic.Configuration.xml) — import once, then maintain your own copy.
- [Releases](https://github.com/MicroMagic-Labs/SCOM.RDS.Synthetic/releases) — sealed management packs and SHA-256 checksums.

Obtain the prerequisites listed in the administration guide from their original publishers. The release ZIP contains the sealed MicroMagic pack, the required unsealed Configuration MP, its guide, release notes, MIT licence and checksums. Keep your configured copy during compatible engine upgrades. Follow the migration instructions in the configuration guide if you use 1.1.0.2. Test the pack in a development management group before rolling it out.

## Configuration guide

<details>
<summary>Setup, validation, troubleshooting and migration</summary>

**MicroMagic | Monitoring engine 1.2.0.0 | Configuration MP 1.0.0.0**

> Smarter monitoring. Less noise. More control.

You shouldn't need to edit scripts just to change which servers SCOM tests. That's why the four groups live in their own unsealed management pack.

### Two management packs, one monitoring solution

The monitoring engine and the groups now live in separate packs. That means you can add or remove a watcher without changing the monitoring code, and future compatible upgrades to the sealed engine can leave your local group configuration alone.

| Pack | Version | How it is used |
| --- | --- | --- |
| Remote Desktop Services Synthetic Monitoring | 1.2.0.0 | Monitoring engine; sealed (.mp) |
| RDS Synthetic Monitoring - Configuration | 1.0.0.0 | Required, editable group configuration (.xml); **keep unsealed** |

The engine finds the four configuration groups by their internal class IDs using the SCOM SDK. It deliberately has no manifest reference to the unsealed pack. Creating new groups with matching display names will not work. Import the supplied configuration XML rather than creating the groups manually.

### Getting started

1. Import the native RDS prerequisites and allow role discovery to complete. Import the supplied unsealed Configuration MP first, followed by the monitoring engine. Use the sealed engine from the release ZIP.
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

### Checking that it works

In Monitoring, open the **RDS Synthetic Monitoring** folder. Check the watcher state, RDP, Gateway and Web state views, then the corresponding performance views. The central discovery and configuration monitors target the All Management Servers Pool. An empty watcher group is a valid opt-out once all four groups can be read; populated watchers with no valid pairs indicate a configuration problem.

If nothing appears, use the Operations Manager PowerShell shell on a management server to inspect the four exact group classes. The following is read-only:

```powershell
Import-Module OperationsManager
$prefix = 'MicroMagic.SCOM.RDS.Synthetic.Configuration.Group'
foreach ($suffix in 'Watchers','SessionHosts','Gateways','WebAccess') {
    $class = Get-SCOMClass -Name "$prefix.$suffix" -ErrorAction Stop
    $groups = @(Get-SCOMClassInstance -Class $class -ErrorAction Stop)
    if ($groups.Count -ne 1) {
        throw "Expected one group for $suffix; found $($groups.Count)"
    }
    $members = @($groups[0].GetRelatedMonitoringObjects(
        [Microsoft.EnterpriseManagement.Common.TraversalDepth]::OneLevel))
    [pscustomobject]@{
        Group = $suffix
        Members = $members.Count
        MemberNames = ($members.DisplayName -join '; ')
    }
}
```

To inspect the discovered endpoint objects:

```powershell
$prefix = 'Windows.RemoteDesktopServices.Synthetic.Monitoring'
foreach ($suffix in 'RdpEndpoint','GatewayEndpoint','WebEndpoint') {
    $class = Get-SCOMClass -Name "$prefix.$suffix"
    Get-SCOMClassInstance -Class $class |
        Select-Object DisplayName, HealthState, InMaintenanceMode
}
```

| Symptom | What to check |
| --- | --- |
| Group class not found | Confirm the required Configuration MP was imported and the SDK account can read it. Do not recreate a similarly named group. |
| Group exists but membership is empty | Check its explicit/dynamic members and exclusions; allow group population to complete. |
| No endpoints | Verify watcher membership, destination membership, agent inventory and excluded self-tests. |
| Discovery or configuration unhealthy | Check the central monitor alert context and Operations Manager event log on the executing management server. Script event 19401 records errors; 19400 reports watcher/destination/transaction counts. |
| Too many transactions | Reduce group membership or tune MaxTransactions after reviewing load. |
| Objects appear but probes fail | Check network reachability from the watcher, expected ports, TLS and HTTP response codes, then review the individual monitor states. |

The probe does not sign in to a desktop or establish an authenticated gateway tunnel. An expected HTTP status does not prove that the service is usable end to end.

### Day-to-day changes

Add or remove members through Authoring > Groups and save in the existing unsealed Configuration MP. Allow group membership and central discovery to refresh. A successful snapshot is designed to remove obsolete watcher/endpoint objects when group membership changes. A discovery query failure does not deliberately publish an empty snapshot. Verify the expected object removals and recoveries in SCOM.

Export the configured MP from **Administration > Management Packs** before major changes, and keep a protected local copy. Do not share an exported populated configuration file publicly; it may contain infrastructure names and IDs.

### Migrating from 1.1.0.2

The previous version was a single unsealed pack. The new configuration groups have different internal IDs; their membership cannot be assumed to carry over automatically.

1. Export the current MP and record all four groups' explicit and dynamic members, exclusions, effective overrides and Run As configuration. Back up relevant configuration and plan for a monitoring gap.
2. Remove any dependent overrides or packs only after backing them up and reviewing their dependencies. Remove the old all-in-one MP before installing the new layout, especially when transitioning to a sealed engine.
3. Import the required unsealed Configuration MP, then the new monitoring engine. Recreate the old selections in the four new groups (destination groups default to all native role instances, so restore exclusions before enabling watchers).
4. Restore Run As assignments and reapply compatible overrides in the appropriate local packs; verify effective monitoring settings.
5. Validate group membership, discovery, probe health, alerts and performance data before expanding coverage. Historical object and data continuity across removal/reinstallation is not guaranteed.

If you need to roll back, remove the new engine and configuration after backing up their settings, account for dependent packs, and restore the previous unsealed MP and its saved configuration. Test the procedure before production use.

### Future compatible engine upgrades

Keep your configured XML unsealed and installed. Upgrade only the engine using the same MP ID, sealing key and compatible workflow IDs. No export or reimport of the existing configuration or override MPs is required for a compatible upgrade. Do not routinely reimport the blank configuration template. If a future configuration schema change is needed, follow the specific migration notes for that release.

### References

- [Create and manage groups in Operations Manager](https://learn.microsoft.com/en-us/system-center/scom/manage-create-manage-groups)
- [Sealed and unsealed management packs](https://learn.microsoft.com/en-us/system-center/scom/manage-overview-management-pack)
- [Select a management pack file](https://learn.microsoft.com/en-us/system-center/scom/select-management-pack-file)

### A note before you deploy

Before deployment, check group membership, discovery and probe results in a development management group. See the [project disclaimer](#disclaimer).

</details>

## Limitations

An expected HTTP response doesn't necessarily mean someone can sign in or launch a desktop. Certificate health is tracked separately, so HTTPS availability can be healthy while a certificate is not. Stages that aren't attempted and missing certificate samples may leave the previous health state unchanged. Keep an eye on probe load as you add watchers and destinations.

## Feedback

Found a bug, spotted something that could be better, or have an idea for a useful addition? We'd love to hear from you. Open a GitHub issue with the MP version, SCOM version and update rollup, target OS, effective workflow configuration, and what you expected versus what actually happened. Please sanitise diagnostics before sharing them and leave out identifying information and secrets.

☕ If these free management packs have helped you, you can [buy me a coffee](https://buymeacoffee.com/micromagic) to support continued development.

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.

## Licence

The MIT licence covers MicroMagic-authored software and accompanying documentation. Obtain Microsoft management packs and other prerequisites separately under the terms of their original publishers.

<details>
<summary>MIT licence terms</summary>

MIT License

Copyright (c) 2026 MicroMagic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</details>

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.
