# Tiyi v3.8.5

<!-- summary: Investigate traffic, verify exceptions and restore policy changes -->

## Highlights

- Investigate access logs with saved comparisons, filtered trends and rankings. Apply a search to update the results, statistics and export together. Path filters preserve case and trailing slashes.
- Review a proposed exception against recent requests and replay the affected traffic. Check which requests would still be blocked before publishing. Review exceptions when they come due and retire them from policy tuning or site protection.
- Open policy version history to find a rule change, compare two versions and review a rollback. Restore selected fields or undo a change while preserving later edits to other rules. Check delivery on each serving node.
- Save policy rate limits as one batch. For a site limit, the console shows the saved rule even when local application fails. Choose **Retry local application** after resolving the error. The CLI prints the committed result before exiting with an error.
- Upgrade one supervised remote Agent at a time from **Nodes → All Nodes**. Review the affected sites, select a signed release and confirm the restart. Check the new process and traffic before moving on. For a rollback, keep the signed archive of the previous healthy worker available.
- Preview, replay, publish and roll back AI tuning changes. Ask Tiya about IP list membership or local GeoIP data. Review the exact entry and scope before approving an unblock.
- Repeated previews of the same unpublished API request draft can reuse one candidate. Review the changes and publish explicitly to activate validation.
- Filter alerts by node and time. Check upstream health by serving node and use the saved configuration to retry failed local applications. With a hard request body limit, inspection accepts a body at the limit and returns HTTP 413 for a body one byte over.

## Upgrade from v3.8.4

Back up the installation, Controller database, keys, Agent state and matching binaries. Follow the [signed update guide](https://www.tiyisec.com/docs/upgrade-migration.html). Restart the Controller to migrate schema 163 to 170 in place. Enrollment is preserved. The migration closes unfinished legacy binary upgrades. Check the running version on each affected host before starting a new run.

For the first upgrade from v3.8.4, manually install the signed v3.8.5 binary on each remote host and enable supervision in the Agent service. Keep the existing environment and state directory. Console upgrades require a supervised Linux Agent and HTTPS access to the Controller. Allow for a service interruption during each restart.

The Controller keeps inline v10 bundles during a mixed rollout. Once all enrolled Agents support shared policy files it can publish v11 bundles. Older binaries cannot read v11. Check node application results, serving grants and real requests through each site. For a Controller downgrade, restore the matching pre-upgrade backups and binaries together. Installations on v3.7.2 or earlier require the fresh-state migration.

## Signed downloads

The Linux amd64 and arm64 archives include the executable, signature, release metadata, notes and license notices. Verify `SHA256SUMS.sig` against `SHA256SUMS` with the published `release-key.pub`, then check the archive hash.
