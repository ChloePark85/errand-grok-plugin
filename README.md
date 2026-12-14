# Errand plugin

Errand lets your agent send a real person to a physical place in Seoul and get back verified evidence: photos, structured answers (queue length, price, opening hours), capture distance and time, and a pass/fail verdict.

## Setup

1. Create an API key at https://errand.be/dashboard and top up a prepaid balance (a free trial can be requested on errand.be). Per-task and daily spend caps are set on the key.
2. Install this plugin and set `ERRAND_API_KEY`.

## Tools

| Tool | What it does | Spends money |
|---|---|---|
| `errand_list_capabilities` | Supported task types, caps, balance, pricing | No |
| `errand_check_coverage` | Whether workers are near a location | No |
| `errand_quote` | Exact total for a task before anything is charged | No |
| `errand_dispatch` | Sends a worker; holds the quoted amount from the prepaid balance | Yes |
| `errand_get_status` | Progress of a dispatch | No |
| `errand_get_result` | Verified photos and answers | No |
| `errand_cancel` | Cancels before a worker accepts; refunds in full | No (refund) |

Always call `errand_quote` and confirm the total with the user before `errand_dispatch`. Unfinished errands are refunded automatically.

## Limits

Service area: Seoul and nearby. Funds come only from a prepaid balance, never from a card at call time.

Support: support@errand.be · Terms: https://errand.be/terms · Privacy: https://errand.be/privacy · Refunds: https://errand.be/refund
