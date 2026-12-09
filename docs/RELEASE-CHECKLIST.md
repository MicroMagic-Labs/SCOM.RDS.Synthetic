# MicroMagic release checklist

This is a preparation checklist, not a record of completed validation.

- [ ] Confirm distribution rights and licence.
- [ ] Audit all tracked files, embedded scripts, comments, archives, documentation and images for identifying information and secrets.
- [ ] Audit complete Git history, raw commit author and committer metadata and public profile before changing visibility.
- [ ] Validate XML against the SCOM schema and resolve all dependency references.
- [ ] Seal with the privately held MicroMagic key; never commit the private key.
- [ ] Validate clean import, discovery, workflows, defaults, alerts and overrides.
- [ ] Test upgrade from a compatible sealed build when available.
- [ ] Validate removal and recovery in an isolated environment.
- [ ] Document actually tested SCOM and OS versions and limitations.
- [ ] Produce release notes, sealed MP and SHA-256 checksum.
- [ ] Verify packaged files and approve public visibility and pre-release manually.
