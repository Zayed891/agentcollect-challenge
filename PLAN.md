# PLAN.md — PostHog UX Bug Detector

## Problem Restatement

Automatically detect broken UX in AgentCollect's PostHog session replays before any user reports it.
Two surfaces in scope: **debtor pages** (payment, dispute) and **client dashboard** (case management, reports).
A "bug" is rarely a crash — it's a button that does nothing, a flow users abandon, a control clicked repeatedly in frustration.

The detector needs to generalise to bugs we can't predict today, which rules out a hardcoded checklist. I'm framing this as a **tenant-aware anomaly-scoring pipeline**.

---

## Signals I Would Target

### Debtor Pages (payment, dispute)

| Signal | What it likely means |
|---|---|
| Rage-clicks on a single element (3+ clicks < 2s) | Button unresponsive or not visibly confirming action |
| Payment page visited → no submission event within session | Flow broken, form error not shown, or CTA missing |
| Dispute page: form opened → abandoned without submit | Confusing form, missing field validation, or dead submit button |
| Same page visited 3+ times in one session | User lost, expected something to change and it didn't |
| Scroll depth < 20% on a page with a required CTA below fold | CTA not reachable or user gave up before finding it |

### Client Dashboard (case management, reports)

| Signal | What it likely means |
|---|---|
| Rage-clicks on filter/sort controls | Filters not applying visibly |
| Report page loaded → no interaction → back navigation | Page loaded broken or empty state with no guidance |
| Case status updated → same case reopened < 5 min later | Update didn't persist or UI didn't reflect the change |
| Error toast shown (if instrumented) with no follow-up action | User saw an error but had no path forward |

---

## Architecture

```
PostHog API (session events)
        │
        ▼
Event Fetcher (polling)
        │
        ▼
Session Scorer
  - applies signal rules per surface (debtor vs dashboard)
  - per-tenant baselines (Dell vs FedEx vs Microsoft etc.)
  - scores each session: signals fired + severity
        │
        ▼
Anomaly Filter
  - deduplicate (same bug, many sessions)
  - threshold: flag if signal fires in >X% of sessions on a page
        │
        ▼
Alert Output
  - severity + signal that fired + page + one-line reason + replay link
```

**Why this shape:**
- **Polling over webhooks initially** — simpler to debug, traffic on two surfaces won't justify webhook infrastructure until we have baseline data.
- **Per-tenant baselines, not global** — dispute themes likely differ per enterprise (Dell warranty vs FedEx shipping vs Microsoft licensing per the job post). A global "dispute abandonment" signal will be noisy across tenants. Tenant-aware thresholds matter.
- **Config-driven rules, not code** — thresholds need tuning once baselines exist. Don't bake them in.

---

## What I Don't Know Yet (Honest Unknowns)

**Questions I'd ask before writing a line of code:**

1. **What events are actually instrumented?** PostHog auto-captures clicks and pageviews, but are custom events fired on payment submit, dispute submit, case status change? Without these I can't distinguish "user submitted" from "user abandoned."

2. **What does normal look like, per tenant?** I have no baseline. Is a 30% abandonment rate on Dell's payment page normal or alarming? Is FedEx's slower because shipping disputes need more research time? I'd need either historical funnel data from PostHog or numbers from the team.

3. **Are debtors intentionally slow?** A debtor spending 10 min on payment might be genuinely deliberating, not stuck. I can't equate time-on-page with friction without context.

4. **PostHog plan and API access?** Session replay event access varies by plan. This affects what raw data I can pull.

5. **Alert destination and severity threshold?** Slack channel, email, dashboard widget? What severity is worth interrupting someone for?

6. **Is there a documented "happy path" per surface?** If yes, I can detect deviation from it directly. If not, I work purely off anomaly signals — slower to tune, more false positives early.

---

## What I Would NOT Do

- Hardcode a list of known bugs — defeats the point, won't catch the bugs we can't predict today.
- Use global thresholds across tenants — Dell and FedEx debtors don't behave the same.
- Alert on every anomalous session — noise kills trust in the system within a week.

---

## Open Questions for the Team

- Can you share an anonymised sample of PostHog event schema so I know what fields I'm working with?
- Is there an existing funnel or conversion metric in PostHog I should treat as ground truth?
- Which channel do you want alerts in, and what severity is worth a notification vs a daily digest?


