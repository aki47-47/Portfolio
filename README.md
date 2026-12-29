# Payment Follow-up (Prototype) — n8n

A shadow-mode, human-in-the-loop accounts receivable (AR) triage and reminder-staging workflow built in **n8n**.

- **Status:** Prototype / shadow mode — **zero external emails, SMS messages, or owner alerts are sent**
- **Storage tables:** `payfollow_outbox` (staged draft reminders and Monday owner digest), `payfollow_run_log` (timings, batch stats, and errors)
- **AI guardrail:** A local model only classifies incoming replies (`Sort the reply`); invoices are **never** automatically marked as paid
- **Case study:** [Download the 2-page PDF case study](./payment-followup-case-study-v4.pdf)
- **Canvas snapshot:** ![n8n Editor Canvas](./assets/n8n-canvas.png)

## How It Works

The workflow separates planning, reply triage, and reporting into three observable branches:

1. **Daily 9am reminders:** Loads sent history and open invoices, plans drafts (`Plan reminders`), writes staged items to `payfollow_outbox` (`Write to test outbox`), filters with `Only customer reminders`, updates follow-up state (`Mark invoice reminded`), and logs batch metrics to `payfollow_run_log`.
2. **Hourly reply check:** Loops sequentially (`One reply at a time`), runs `Sort the reply` using a `Local model`, routes failures to `AI unavailable`, evaluates outcomes (`Decision`), updates handling states, and records latency.
3. **Monday summary:** Aggregates invoices and run logs into an owner digest (`Build owner summary`) and saves it to the outbox for manual review rather than auto-emailing.

## Safety & Guardrails

- **No autonomous settlement:** Bank feeds and ERP/accounting records remain the source of truth for paid invoices.
- **Observable outages:** Model restarts or timeouts are caught by `AI unavailable` and logged with timing data.
- **Human review queue:** Finance staff inspect `payfollow_outbox` before any follow-up is sent.

## Suggested Repository Layout

```text
.
├── README.md
├── payment-followup-case-study-v4.pdf
├── assets/
│   └── n8n-canvas.png
└── workflow/
    └── payment-followup.json   # Sanitized n8n export (no credentials, tokens, or PII)
```

## Production Hardening Checklist

1. **Idempotency & concurrency:** Add deduplication keys on reminder batches and enforce locking around `One reply at a time`.
2. **Source-of-truth reconciliation:** Tie paid status updates exclusively to ERP webhooks or reconciled bank feeds.
3. **Sender & PII controls:** Add suppression lists, approval gates, and redaction before enabling live email, SMS, or Slack delivery.
4. **Baselines:** Replace illustrative pilot numbers with real invoice counts, DSO, classification precision, and review hours.

