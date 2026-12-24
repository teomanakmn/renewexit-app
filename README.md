# RenewExit

**Know what renews. Know what it costs. Know how to leave.**

A free, privacy-first iPhone app for manually tracking subscriptions, free trials, and structured cancellation plans.

**[Download on the App Store](https://apps.apple.com/tr/app/renewexit/id6783497676?l=tr)**

> Public product showcase. Production source code is currently private.

<p>
  <img src="assets/renewexit-subscriptions.webp" alt="RenewExit subscriptions screen showing monthly and annual plans, a free trial, and an estimated monthly cost. Interface shown in Turkish." width="250">
  &nbsp;&nbsp;
  <img src="assets/renewexit-exit-result.jpg" alt="RenewExit Exit Plan flow recording cancellation outcome: cancelled or paused, kept, or finish later." width="250">
  &nbsp;&nbsp;
  <img src="assets/renewexit-exit-timeline.jpg" alt="RenewExit Exit Plan timeline tracking Goal, Route, Result, and Access End date." width="250">
</p>

## Why RenewExit

Most subscription trackers stop at reminding you that a charge is coming. RenewExit pairs renewal tracking with **Exit Plans**—a guided, four-step cancellation workflow (`Goal → Route → Result → Access end`) so you know both when a plan renews and exactly how to leave it.

## Key features

- **Manual subscription & trial tracking:** Record monthly/annual plans and free trials with estimated monthly cost rollups.
- **Guided Exit Plans:** Choose how a service is managed (App Store, web/provider, or manual guidance), record the outcome (*cancelled/paused*, *kept*, or *finish later*), and track access until the final end date.
- **Local renewal reminders:** Schedule on-device reminders ahead of renewal or trial expiration dates.

## Product & engineering decisions

- **Monthly cost normalization:** Annual commitments are normalized to monthly equivalents alongside monthly plans, while free trials are tracked separately so active estimates reflect real recurring spend (e.g., `₺119,99 + ₺179,99 + (₺899,99 ÷ 12) = ₺374,98/mo` in the first screenshot, with the active free trial excluded from the paid total).
- **Explicit cancellation boundaries:** RenewExit models the exit workflow and keeps a clear timeline of decisions and access-end dates, but never claims to cancel subscriptions automatically—the user completes cancellation directly with the provider.
- **Manual tracking over credential scraping:** Requiring manual entry avoids bank connections, email inbox scanning, and third-party aggregators.
- **Local-first & zero accounts:** All records and reminders stay on-device in `SwiftData`, with no sign-in, cloud sync, or paid tier.

## Built with

Swift · SwiftUI · SwiftData · UserNotifications

## Availability

Completely free for **iPhone** on the [App Store](https://apps.apple.com/tr/app/renewexit/id6783497676?l=tr).
