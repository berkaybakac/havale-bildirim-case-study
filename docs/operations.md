# Operating a cashier installation

## Install and accept a release

The tagged Windows workflow runs tests, checks the tag against the application version and changelog, and publishes the per-user installer with a SHA-256 checksum. The office check exercises the installer, sign-in and recovery. Site acceptance checks the configured bank and printer at the till. Version 1.0.0 reached its first documented cashier installation on 13 November 2026. <!-- HB-004 HB-014 HB-021 SF-01 -->

An interactive logon task starts the app under the cashier’s account. A watchdog can restart it while the user is signed in. A per-user lock prevents competing instances. Reopening the app deliberately brings the cashier window forward, while a routine watchdog launch can leave it minimized. An office exercise killed and restored the process and checked that data survived reinstallation. <!-- HB-004 -->

A local PIN gates edits in the settings panel. On Windows, the app protects stored bank secrets and cached access tokens at rest with current-user DPAPI. Software running as that Windows user shares the same trust boundary. A settings save stages replacement secrets before publishing their references. Site settings, SQLite transfer history, WAL files, and migration backups rely on local access controls. <!-- HB-007 HB-010 HB-012 HB-014 -->

## Read a support report

A local support CSV distinguishes bank failures, recorded displays, queued receipts and transport sends. From the December 2026 build, it counts items awaiting account verification. A bounded journal groups recurring errors. An unreadable database still permits a limited report. If saving fails, cashiers can copy a short summary. <!-- HB-009 HB-019 HB-020 -->

| Question | One till and one reported bank connection, 13 November through 24 November 2026 at 08:00:18 Türkiye time |
| --- | --- |
| Was monitoring active? | The export recorded 14,994 successful and 220 failed poll attempts, with successes on 12 calendar dates. <!-- HB-020 SF-08 SF-11 --> |
| Did transfers appear after bank recovery? | The persisted connection summary recorded four outage starts and four recoveries. Recovery polls detected three transfers. <!-- HB-001 HB-020 SF-12 --> |
| Which displays have individual records? | Seven days of event detail hold 87 display acknowledgements for 87 distinct transfers. The export totals 112 through collection, leaving 25 without event detail. <!-- HB-020 SF-06 SF-16 SF-17 --> |
| What is the latency baseline? | The export, collected on v1.1.3, reports 112 retained bank-time samples. Time to display acknowledgement was 24.45 seconds at the median and 59.26 at p95. Match windows, endpoints, sampling and versions. <!-- HB-017 HB-020 SF-09 SF-14 --> |

## Match the test to the claim

- **Bank integration.** On 19 November 2026, a site running v1.1.3 verified alerts for the selected account under a consent covering two accounts. An office exercise used simulated activity to check that one unavailable bank left a second bank free to notify and print. <!-- HB-007 HB-015 SF-05 -->
- **Cashier interaction.** An office Windows test kept keyboard focus in the foreground application while a popup appeared. After a restart, the waiting overflow alert appeared. Fixtures cover the shift-close confirmation state, repeat press, and cancellation. <!-- HB-003 HB-016 -->
- **Printer output.** In the 11 November 2026 office test, reconnecting a network printer produced one physical receipt for the waiting job. The field export recorded 109 automatic transport sends and three expirations. During Windows queue acceptance, check paper output, text, width and cut. Use raw TCP on a trusted local network. <!-- HB-002 HB-005 SF-10 SF-15 -->
- **Support and retention.** The report carries seven days of event detail and up to 24 months of work aggregates. Keep the detailed export local. Record the version and window. Count manual sends separately. <!-- HB-009 HB-020 SF-10 SF-16 -->

[Architecture](architecture.md) · [Design decisions](decisions.md) · [Case study](../README.md)
