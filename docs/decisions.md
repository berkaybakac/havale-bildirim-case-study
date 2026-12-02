# Design decisions

## When is it safe to advance a bank checkpoint?

A response can be valid for the first page and incomplete on the second. Advancing to the next interval would leave a gap. The app waits for a complete window and stores a stable identity for each incoming movement. Repeating a window therefore costs another read, while transfers already stored retain their notification and receipt history. Each connection can progress independently. <!-- HB-001 HB-006 HB-007 HB-008 -->

On 11 November 2026, six pre-field credits had distinct identities and all five comparable balance changes matched. On 13 November 2026, a signed third-bank sandbox probe returned 24 distinct references consistently. Only 21 of 23 adjacent balance changes matched, so I kept it in diagnostics. <!-- HB-006 HB-013 SF-19 SF-20 -->

## Who decides whether to print again?

A printer may disconnect before a send, during it or after accepting all bytes. The operator needs a different action in each case. The app claims a job durably before transmission and keeps the result separate from the transfer itself. <!-- HB-002 -->

| Last observable event | Next action |
| --- | --- |
| No bytes could have gone out | Retry with backoff while the job remains eligible. Check its age before sending. <!-- HB-002 --> |
| Transmission might have begun | Mark it uncertain. The cashier checks the paper and resolves any outstanding Windows print job before approving a marked copy. <!-- HB-002 --> |
| The process stopped mid-send | Successful startup recovery marks the receipt uncertain. If recovery fails, the receipt stays blocked until a later startup succeeds. <!-- HB-002 --> |
| Transport completed, but saving the result failed | While the process is running, retry the database write without sending the job again. After a restart, the same startup recovery rule applies to a job still recorded as sending. <!-- HB-002 --> |
| The pending automatic job expired before transmission | Put it in the attention list. A confirmed first print carries the ordinary receipt label. <!-- HB-002 HB-018 HB-019 --> |

In a 10 November 2026 paper test, a thermal printer ignored character-table selection. Bounded raster bands reproduced Turkish text, including on a long receipt, at the cost of more bytes. Code-page output remains available for compatible printers. <!-- HB-005 -->

## What belongs on a signed handover?

Transfers can surface after handover. Closing requests fresh reads and gives recently responsive connections about 20 seconds to finish. The screen lists unchecked connections and the printout flags an incomplete check. The next shift can open at the same cutoff. A transfer at that instant belongs to the new shift by bank time. <!-- HB-011 HB-016 -->

The app freezes the items and totals before printing the handover. Paper has two spaces for handwritten signatures. A later posting can enter a separate supplement. Reprinting the original reproduces what the outgoing cashier saw. <!-- HB-011 -->

## How fast should a healthy connection poll?

A 16 November 2026 trace showed 60.2-second poll gaps. I traced them to an installer override and set the v1.2.0 default to a two-second wait after a healthy poll. Batched movement lookups and coalesced idle writes reduce SQLite work while new transfers persist promptly. The earlier export gives the field latency baseline. <!-- HB-017 SF-13 SF-14 -->

Version 1.2.0 groups transfers found at least ten minutes late by default and offers a confirmed batch print for eligible receipts. A sampled bank HTTP clock offset adjusts late-arrival classification. Receipt expiry and measured popup latency use the workstation clock. Refunds stay visible and do not trigger the usual payment chime on their own. <!-- HB-018 HB-017 SF-09 -->

[Architecture](architecture.md) · [Case study](../README.md)
