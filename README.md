# ProcurePulse - LINE Procurement Lookup Bot

GitHub-ready n8n portfolio project for a procurement status chatbot.

## Highlights

- LINE Webhook integration
- Hybrid intent detection: rule-based first, Ollama AI fallback when ambiguous
- Demo-only procurement data, safe for public GitHub
- `/table` and `/detail` render as LINE Flex Message cards
- `/status` returns a compact text response
- Not-found and missing-reference handling
- Masked audit logging

## Architecture

```text
LINE Webhook
  -> Parse Message
  -> Use AI Fallback?
      -> AI Intent Classifier + Ollama, when ambiguous
      -> Lookup Demo Data
  -> Build LINE Message
      -> Text message for status/help/errors
      -> Flex Message for detail/table
  -> Reply to LINE
```

## Commands

```text
/help
/status 2000000001
/detail 4500000001
/table AA12345678
/support 2000000001
```

## Demo References

| Type | Value |
|---|---|
| PR | 2000000001 |
| PR | 2000000002 |
| PO | 4500000001 |
| eProNo | AA12345678 |
| eProNo | AO123456789012 |

## Environment Variables

Create environment variables in your n8n environment.

```bash
LINE_CHANNEL_ACCESS_TOKEN=your_line_channel_access_token
```

## Ollama Setup

Install and run Ollama locally, then pull the demo model:

```bash
ollama pull llama3.2:3b
```

In n8n, configure the Ollama credential for the `Ollama Chat Model` node.

## LINE Flex Message

`/table` and `/detail` return a Flex Message card with a two-column layout:

```text
Field | Value
Status badge
PR No
PO No
eProNo
Requester
Vendor
Amount
Current Step
Remark
```

This makes the LINE output look more like an enterprise chatbot than a plain text table.

## Public GitHub Safety

This repository intentionally uses demo data only. Do not commit:

- Real LINE access tokens
- Airtable/Google credentials
- Real procurement data
- Company names, vendor names, employee names, or internal URLs

## Import to n8n

1. Open n8n
2. Import `workflows/procurepulse-line-bot-demo.json`
3. Configure LINE and Ollama credentials/environment variables
4. Test with the cases in `TEST_CASES.md`
5. Activate the workflow

## Next Improvements

- Connect real data source via Google Sheets, Airtable, PostgreSQL, or ERP API
- Add carousel view for multiple matching PR/PO records
- Add SLA color rules for overdue delivery
- Add admin-only commands for support team
