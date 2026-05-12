# Test Cases

| Case | Input | Expected |
|---|---|---|
| Help | `/help` | Text help message |
| Status | `/status 2000000001` | Compact text status |
| Detail Flex | `/detail 4500000001` | LINE Flex Message card |
| Table Flex | `/table AA12345678` | LINE Flex Message table card |
| Natural language | `ช่วยเช็คสถานะ PR 2000000001 ให้หน่อย` | Compact status |
| Missing reference | `ช่วยเช็คให้หน่อย` | Ask user for PR/PO/eProNo |
| Not found | `/status 2999999999` | Not-found message with demo examples |
| Support | `/support 2000000001` | Contact support instruction |
| AI fallback | `เลข 2000000001 เป็นยังไงบ้าง` | AI can classify ambiguous intent; defaults to status if needed |

## Flex Message Checks

For `/table` and `/detail`, confirm that LINE displays:

- ProcurePulse title
- Reference value
- Status badge
- Two-column field/value rows
- Demo safety footer
