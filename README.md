# Inbox Kernel

A design for a local SwiftUI app that would turn incoming messages into records people can review.

**Status — concept.** This repository contains design notes and a publishing script. It has no Xcode project, mock provider or live inbox connection.

## First milestone

Use sample messages to test a single workflow. Classify a receipt, match the sender to a company and put the result in a review queue. Keep the source message ID with every proposed record.

## Proposed pipeline

```text
InboundEmail → EmailProvider → EmailIngestionEngine
  → EmailClassifier → EntityResolver → SwiftData → Review Queue
```

## Possible uses

- Build contact and company timelines.
- Flag receipts, offers, coupon codes and account notices.
- Surface messages from care providers for personal review without interpreting medical information.

## Design constraints

Keep records local. Require review before any ledger entry. Never send or delete messages automatically.
