# Tiyi v3.8.2

## Highlights

- Fresh installations ship OWASP CRS 4.25.2 LTS. Import and preview a signed CRS 4.31.0 package before activating it on a canary policy. Tiyi tests method and protocol allowlists against the candidate rules and checks enabled plugins and site overrides. Existing policies retain their selected rulesets.
- The embedded stack uses Caddy 2.11.9 and Coraza 3.8.1 with Tiyi's audit metadata. This update also refreshes security-sensitive dependencies and fixes Caddy reload recovery, managed ACME order polling, and mixed HTTP/HTTPS origin validation.
- Access, security and error logs and Event Analysis validate retained time ranges before querying. Refresh and perspective changes preserve an imported investigation window. The console keeps applied filters, exports and historical metric windows aligned.
- Formatted SIEM output maps events to OCSF 1.4.0 classes inside RFC 5424 messages. Agent observation storage bounds each stream and reports backpressure when its durable queue reaches capacity.
- The optional AI assistant shows per-answer public research sources when research is enabled. The console improves mobile site actions, keyboard navigation, password changes and recovery-code handling. Disabling or materially changing an alert rule closes its open occurrences with lifecycle history, including edits through the local admin socket.
- The CLI can inspect, import and bind CRS exclusion packages and select a managed certificate without changing an existing TLS mode.

## Upgrade from v3.8.1

Back up the complete installation and its binary, perform the routine signed update, then restart and verify service health, node application, and site traffic. Keep the existing state and Agent enrollments. Upgrade Controllers and remote Agents before rolling out a new CRS package. Review SIEM mappings if you already consume the OCSF formatter. [Backup and signed update guide](https://www.tiyisec.com/docs/upgrade-migration.html)

The v3.8.0 state boundary still applies. For v3.7.2 and older installations, follow the documented fresh-state migration and re-enroll remote Agents.

## Signed downloads

Linux amd64 and arm64 archives contain the executable, its signature, release metadata, these notes, and license notices. Verify `SHA256SUMS` and `SHA256SUMS.sig` with the published `release-key.pub`.
