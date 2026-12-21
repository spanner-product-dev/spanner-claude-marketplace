# forge-scan/v2 (agreement facts): DRAFT, NOT LIVE

**Do not use this yet.** Production SpannerOS accepts `forge-scan/v1` only. A v2 file, or any entry with
an `agreementFacts` key, is refused whole. This file becomes the rule only when Mason says v2 is live on
prod (SpannerOS migration bd_052, not built; during the switch the door should accept v1 and v2).
Source: Arne's draft `forge-scan-v2-agreement-facts.md` and guide v3, 2026-12-18. Nothing here has been
run against the door.

## What changes from v1

1. `"schema": "forge-scan/v2"`.
2. An entry may carry `agreementFacts`: 1 to 6 facts, at most one of each kind. Leave the key out when
   there are none (never an empty list).
3. Nothing else changes: same keys, names, folder and bulletin file.

## A fact

`{"kind": "signer", "value": "Jane Doe", "title": "CEO", "link": "https://..."}`

Fields: `kind`, `value` (never empty), `link` (https, at most 500 characters: the message it comes from),
`title` (signer only, at most 120, only if stated), `date` (timing only, YYYY-MM-DD, only if an exact date is stated). No other fields.

| kind | value |
|---|---|
| `legal_entity` | the client's legal name exactly as written, at most 120 |
| `signer` | full name of who signs for the client, at most 120; the decision maker alone is not a signer |
| `scope_change` | one neutral line on a deliverable added, removed or changed, at most 240 |
| `timing` | one line on start, kickoff, duration or deadline, at most 240 |
| `payment_terms` | one line on the payment structure as stated, at most 240 |
| `agreement_type` | exactly `t_and_m` or `fixed`, only when someone says fixed fee, time and materials, T&M, hourly or the like |

## Rules

- Stated, never inferred; never carried over from another day. Each fact's link is its own message.
- Same privacy and business-only filters as every row. No phone numbers, addresses, personal finances or health.
- **Confidential clients:** a legal name is a legal name. Do not write `legal_entity` for a client the run
  prompt marks confidential until Mason says how SpannerOS should hold it (code name rule). Open question.
- `payment_terms` may repeat a stated figure in Arne's draft; the main skill forbids dollar figures in
  summaries. Mason to decide which wins.
- A failing fact is dropped alone and its entry kept.
- SpannerOS shows facts on the deal as suggestions to confirm; nothing fills an agreement until someone confirms.
