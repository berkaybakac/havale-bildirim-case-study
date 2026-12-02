# From a bank statement to a shift report

The cashier app runs in the signed-in Windows session. C# and .NET handle bank reads, local storage and delivery. Avalonia owns the tray, transfer list and popups. SQLite holds the state the next process will need when the till restarts. <!-- HB-001 HB-002 HB-003 HB-004 HB-007 HB-021 -->

```mermaid
---
config:
  flowchart:
    padding: 16
    diagramPadding: 20
    nodeSpacing: 32
    rankSpacing: 36
---
flowchart TD
    banks["Bank statements"] --> poll["Independent poller for each connection"]
    poll --> ingest["Validate the complete window and identify incoming transfers"]
    ingest --> store[("SQLite · transfers, checkpoints and delivery state")]
    store --> alert["Desktop popup and sound"]
    store --> print["Receipt worker"]
    print --> device["Network printer or Windows print queue"]
    store --> shift["Shift snapshot and later supplements"]
    shift --> report["Optional handover print"]
```
<!-- HB-001 HB-002 HB-003 HB-005 HB-007 HB-008 HB-011 -->

| Part | Responsibility |
| --- | --- |
| Bank adapters | Normalize statements, handle paging and scope reads to each connection. <!-- HB-006 HB-007 HB-008 --> |
| Transfer processor and SQLite | Decide which arrivals to show, enforce identity and persist work across restarts. <!-- HB-001 HB-007 --> |
| Desktop and printer workers | Show payments in the cashier’s session, send receipts and reproduce a closed shift’s report. <!-- HB-002 HB-003 HB-004 HB-011 --> |

## What a successful bank read means

Garanti BBVA reads at consent level with a fresh token per page. Setup suggests accounts seen in the last 14 days of bank movements and accepts manually entered IBANs. In the December 2026 build that follows the field version v1.2.0, I added account verification. With a filter active, a payment must match by IBAN or verified branch and account mapping. Under an active filter, identifiable incoming movements with unresolved membership wait for verification. A malformed IBAN or conflicting account mapping can also trigger review. A movement with no usable account identity stops the poll. <!-- HB-006 HB-015 -->

Enpara splits the interval into bank-local days. A recognized empty day can complete. A response that promises another page must provide a valid continuation. The poller, settings panel and support tool coordinate token issuance and reuse a protected local cache. Ticket pagination has fixture coverage. A third bank was evaluated through a separate diagnostic probe. <!-- HB-008 HB-012 HB-013 -->

## What survives a restart

The default first-sync lookback is 24 hours. During that first sync, unknown-time movements and movements earlier than two minutes before the saved monitoring start enter silently. Later polls overlap the last successful boundary. Catch-up from that boundary is capped at the bank’s 30-day query limit. <!-- HB-001 -->

SQLite stores movements with their delivery states. Retained keys absorb replays after a crash between insert and checkpoint. Schema migrations back up the database, preserve receipt states and frozen reports, leave unknown connections unassigned and hold eligible prior payments for account verification. A replacement database starts a fresh baseline and can alert again on a recent payment. <!-- HB-001 HB-007 HB-011 HB-015 -->

## Three views of the same transfer

- **At the till**, a pending popup waits for screen space without taking keyboard focus. The app saves a display acknowledgement. A crash before that save can replay the popup. Cashiers can search and filter recent transfers while each connection keeps polling. <!-- HB-001 HB-003 HB-007 HB-015 HB-019 -->
- **At the printer**, automatic sends, confirmed manual prints and reports share one lock. The worker checks eligibility again after acquiring it. A pending receipt that ages out can appear beside a successful bank transfer in the cashier’s attention list. <!-- HB-002 HB-011 HB-018 HB-019 -->
- **At handover**, bank time determines the shift. Test transfers and items awaiting account verification are excluded. Transfers outside a shift or without a timestamp stay unassigned. Eligible transfers count regardless of receipt status. Reprints use the frozen snapshot. Cashiers can issue supplements for later discoveries. <!-- HB-011 HB-016 -->

[Design decisions](decisions.md) · [Operations](operations.md) · [Case study](../README.md)
