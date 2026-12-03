# Havale Bildirim

**When is a bank transfer really new, and who decides whether its receipt prints again? Those two questions shaped the Windows app I built to tell a cashier that a customer's transfer has arrived, typically within half a minute of the bank's timestamp. One till handles about ten transfers a day.** <!-- HB-021 HB-001 HB-017 SF-06 SF-09 -->

The app reads the bank in overlapping passes and advances its checkpoint only after a complete window, and a stable identity for each movement lets SQLite record every transfer once. If the app cannot tell whether a receipt reached the printer, it never prints it again by itself: the cashier can approve a reprint, marked as a copy. Pending alerts come back after a restart without taking keyboard focus from the till, and the shift closes with a frozen itemized report. <!-- HB-001 HB-002 HB-003 HB-004 HB-006 HB-011 HB-014 -->

[Field results](#what-happened-at-the-counter) · [Architecture](docs/architecture.md) · [Design decisions](docs/decisions.md) · [Operations](docs/operations.md)

![Cashier screen with two synthetic transfers, bank and printer status, a shift control and a print action beside each transfer](assets/cashier.png)

*The v1.2.0 cashier window, rendered on macOS with synthetic transfers. Both automatic jobs expired before sending. **Yazdır** requests a first print.* <!-- HB-019 HB-018 HB-002 HB-021 -->

## What happened at the counter

Collected on v1.1.3, the export covers one till and one reported bank connection from 13 to 24 November 2026 at 08:00:18 Türkiye time. <!-- HB-020 HB-021 SF-01 SF-06 -->

| Question | What the installation recorded |
| --- | --- |
| How many transfers arrived? | 112 distinct incoming bank transfers and 112 alerts recorded as shown. By detection date, 110 transfers fell on 13–23 November, averaging 10 a day. <!-- HB-021 SF-06 --> |
| What did repeat bank reads do? | SQLite suppressed 6,455 repeat observations and silently stored ten historical movements at first sync. <!-- HB-001 SF-07 --> |
| How fast did alerts appear? | From the bank timestamp to the app's display acknowledgement, the median was 24.45 seconds and p95 was 59.26 seconds across 112 samples. <!-- HB-017 HB-020 SF-09 --> |
| What did the printer transport record? | Of 112 eligible automatic jobs, 109 transport sends and three expirations were recorded. The export counted six manual sends separately. <!-- HB-002 HB-020 SF-10 --> |
| What did recovery pick up? | The persisted connection summary recorded four outage starts, four recoveries and three transfers detected on recovery polls. <!-- HB-020 SF-12 --> |
| How many shifts closed? | The export recorded eight shift closures. <!-- HB-011 SF-08 --> |

## From bank statement to shift handover

**Read the selected accounts.** Each bank connection polls independently and advances its checkpoint after a complete read. Garanti BBVA and Enpara share a transfer model. The Garanti setup can select accounts under one bank consent. <!-- HB-001 HB-006 HB-007 HB-008 HB-015 -->

**Keep checkout in focus.** A unique movement key makes overlapping reads idempotent. Cashiers can search and filter recent transfers while popups wait for space and receipts proceed independently. Late arrivals appear together for review and optional batch printing. <!-- HB-001 HB-002 HB-003 HB-018 HB-019 -->

**Handle the printer as a separate device.** The app claims a receipt job before sending to an ESC/POS network printer or Windows RAW queue. It backs off and retries eligible jobs known to be unsent. If a send may have started, cashiers check the paper and resolve any outstanding Windows print job before approving a marked copy. <!-- HB-002 HB-005 -->

**Preserve the handover.** Closing a shift requests a final bank check, flags unchecked connections and freezes totals by currency and refund status. The next shift can start at the same cutoff. Cashiers can add late discoveries in a separate supplement. <!-- HB-011 HB-016 -->

**Support a running till.** A per-user watchdog restarts the app in the signed-in session, upgrades preserve local delivery history, and the support export distinguishes bank polls, displayed alerts and printer sends. <!-- HB-004 HB-007 HB-009 HB-010 HB-014 HB-017 HB-020 HB-021 -->

Related case studies · [Restaurant Order Pickup](https://github.com/berkaybakac/restaurant-pickup-case-study) · [Turnstile Device Agent](https://github.com/berkaybakac/turnstile-case-study) · [engineering case index](https://github.com/berkaybakac/berkaybakac/blob/main/case-studies.md#havale-bildirim)
