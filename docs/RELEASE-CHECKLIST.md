# MicroMagic release checklist

This is a preparation checklist, not a record of completed validation.

- [ ] Confirm distribution rights and licence.
- [ ] Audit all tracked files, embedded scripts, comments, archives, documentation and images for identifying information and secrets.
- [ ] Audit complete Git history, raw commit author and committer metadata and public profile before changing visibility.
- [ ] Validate XML against the SCOM schema and resolve all dependency references.
- [ ] Seal only the monitoring engine with the privately held MicroMagic key; never commit the private key. Keep the Configuration MP unsealed.
- [ ] Import the native dependencies and required Configuration MP, then the sealed engine; verify no manifest reference to the unsealed pack.
- [ ] Confirm all four groups are editable in the console, empty watchers are intentional, default destination groups are populated, and explicit membership/exclusions work.
- [ ] Test direct membership, self-test exclusion, group SDK permissions, transaction limit, and missing Configuration MP/group handling. Verify both discovery and central health scripts.
- [ ] Test adding/removing watchers and destinations, confirm successful snapshot removal and verify probe health/alerts/performance.
- [ ] Validate migration from 1.1.0.2 and subsequent compatible engine-only upgrade with configured groups retained.
- [ ] Validate clean import, discovery, workflows, defaults, alerts and overrides.
- [ ] Test upgrade from a compatible sealed build when available.
- [ ] Validate removal and recovery in an isolated environment.
- [ ] Document actually tested SCOM and OS versions and limitations.
- [ ] Produce release notes, sealed engine, unsealed Configuration XML and SHA-256 checksums.
- [ ] Verify packaged files and approve public visibility and pre-release manually.
