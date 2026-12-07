# Tiyi v3.8.3

## Highlights

- In API Assets, review saved request and response examples together, compare the learned request structure, and use it to draft a request definition. Sampling keeps a bounded set of successful JSON exchanges, with up to six pairs while watching an endpoint. Saved examples can contain application data. Use the existing access permissions to control who can view them, or set `TIYI_API_EXAMPLES=off` and restart the corresponding processes to disable sampling.
- Site archive imports can pause and resume with the original JSON file. The console and CLI distinguish saved entries from configuration publication, and the importer reuses shared resources already saved from the archive.
- Site edits and WAF mode changes report publication progress for the submitted change. Policy description edits and eligible display-name changes can save without reloading the proxy. Manual IP lists support incremental edits, and the rule exception editor lets you select CRS rules from the policy ruleset.
- Shared policy files and compact configuration inputs reduce duplicate work on large deployments. HTTP/1.1 connection handoff is bounded during supported local configuration switches. Exact HTTP status totals use less memory.
- Console tabs coordinate session refresh and sign-out. Management pages support search as you type and put refresh, filters, and primary actions in a consistent layout.

## Upgrade from v3.8.2

Back up the complete installation and matching binary, then follow the signed update guide. Retain the existing Controller state and Agent enrollments. Restart and verify service health, configuration publication, and normal site traffic.

Controllers and Agents accept the previous configuration bundle format. The Controller uses it while any enrolled Agent has yet to advertise shared policy files. Upgrade the Agents and verify their application results. For a rollback after upgrading the Controller state or publishing the new bundle format, restore the matching pre-update Controller backup and, where applicable, Agent state. For v3.7.2 and earlier, follow the fresh-state migration. [Backup and signed update guide](https://www.tiyisec.com/docs/upgrade-migration.html)

## Signed downloads

The Linux amd64 and arm64 archives include the executable, its signature, release metadata, these notes, and license notices. Verify `SHA256SUMS` and `SHA256SUMS.sig` with the published `release-key.pub`.
