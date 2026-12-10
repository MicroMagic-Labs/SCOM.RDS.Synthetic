# RDS Synthetic Monitoring — configuration and operations

**MicroMagic | Monitoring engine 1.2.0.0 | Configuration MP 1.0.0.0 | Development candidate**

> Smarter monitoring. Less noise. More control.

You shouldn't need to edit scripts just to change which servers SCOM tests. That's why the four groups live in their own unsealed management pack.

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

## Checking that it works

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

## Day-to-day changes

Add or remove members through Authoring > Groups and save in the existing unsealed Configuration MP. Allow group membership and central discovery to refresh. A successful snapshot is designed to remove obsolete watcher/endpoint objects when group membership changes. A discovery query failure does not deliberately publish an empty snapshot. Verify the expected object removals and recoveries in SCOM.

Export the configured MP from **Administration > Management Packs** before major changes, and keep a protected local copy. Do not share an exported populated configuration file publicly; it may contain infrastructure names and IDs.

## Migrating from 1.1.0.2

The previous version was a single unsealed pack. The new configuration groups have different internal IDs; their membership cannot be assumed to carry over automatically.

1. Export the current MP and record all four groups' explicit and dynamic members, exclusions, effective overrides and Run As configuration. Back up relevant configuration and plan for a monitoring gap.
2. Remove any dependent overrides or packs only after backing them up and reviewing their dependencies. Remove the old all-in-one MP before installing the new layout, especially when transitioning to a sealed engine.
3. Import the required unsealed Configuration MP, then the new monitoring engine. Recreate the old selections in the four new groups (destination groups default to all native role instances, so restore exclusions before enabling watchers).
4. Restore Run As assignments and reapply compatible overrides in the appropriate local packs; verify effective monitoring settings.
5. Validate group membership, discovery, probe health, alerts and performance data before expanding coverage. Historical object and data continuity across removal/reinstallation is not guaranteed.

If you need to roll back, remove the new engine and configuration after backing up their settings, account for dependent packs, and restore the previous unsealed MP and its saved configuration. Test the procedure before production use.

## Future compatible engine upgrades

Keep your configured XML unsealed and installed. Upgrade only the engine using the same MP ID, sealing key and compatible workflow IDs. No export or reimport of the existing configuration or override MPs is required for a compatible upgrade. Do not routinely reimport the blank configuration template. If a future configuration schema change is needed, follow the specific migration notes for that release.

## References

- [Create and manage groups in Operations Manager](https://learn.microsoft.com/en-us/system-center/scom/manage-create-manage-groups)
- [Sealed and unsealed management packs](https://learn.microsoft.com/en-us/system-center/scom/manage-overview-management-pack)
- [Select a management pack file](https://learn.microsoft.com/en-us/system-center/scom/select-management-pack-file)

## A note before you deploy

This is a development candidate. Clean imports, sealed deployment, SDK execution, group editing and upgrade behaviour must still be validated in SCOM. See the [project disclaimer](../README.md#a-note-before-you-deploy) and [release checklist](RELEASE-CHECKLIST.md).
