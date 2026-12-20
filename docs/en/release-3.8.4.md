# Tiyi v3.8.4

## Highlights

- Ask Tiya about an alert in the console or a paired direct message. Connect a WeCom, Feishu, DingTalk, Slack or Telegram bot in AI settings. Personal pairings start read-only. Sending notifications to a group grants no management access.
- Review a proposed change in the Web assistant before confirming it. Direct-message changes require explicit opt-in during pairing, the relevant permissions and a single-use confirmation code valid for five minutes. Check the result before retrying an interrupted operation.
- Pin the assistant beside logs, resize it or collapse it while a reply is in progress. Lists adapt to narrow screens, and editors warn before discarding unsaved changes. Open the certificate expiry counts on Overview to review expiring certificates and check the last 24 hours of ACME failures.
- In API Assets, inspect the field structure of a single request and response pair separately from aggregate learning results. Samples show their expiry time and can be evicted early under quota pressure.
- The Controller limits concurrent bulk reads and configuration edits separately. Large GeoIP imports write in chunks while the current dataset stays available. If a busy Controller rejects a request, respect the retry delay and check saved changes before resubmitting.

## Upgrade from v3.8.3

Back up the full installation and matching binary. Follow the [signed update guide](https://www.tiyisec.com/docs/upgrade-migration.html), retain Controller state and Agent enrollments, then restart. Startup migrates the database in place. Check service health, node configuration results and normal site traffic. For rollback, restore the matching pre-upgrade backup and binary. Installations on v3.7.2 or earlier require the fresh-state migration.

AI remains off by default. [Set up a trusted bot](https://www.tiyisec.com/docs/operations.html#tiya-chat) and test a read-only question before enabling changes. Private conversations pass through the messaging provider. Anyone who controls a paired account with management access can confirm changes within its permissions.

## Signed downloads

The Linux amd64 and arm64 archives include the executable, its signature, release metadata, these notes and license notices. Verify the signature on `SHA256SUMS` with `SHA256SUMS.sig` and the published `release-key.pub`, then check the archive hash.
