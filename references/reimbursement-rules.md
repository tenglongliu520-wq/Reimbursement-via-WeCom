# Reimbursement rules

## Contents

1. Observed Enterprise WeChat route
2. Source priority and field mapping
3. Expense-description format
4. Attachment rules
5. Validation checklist
6. Ambiguity and exception rules

## 1. Observed Enterprise WeChat route

The demonstrated Windows Enterprise WeChat flow is:

`工作台` → `审批` → `报销` → `提交申请`

The demonstrated administrative reimbursement used:

| Field | Demonstrated value |
| --- | --- |
| 报销类型 | 其它 |
| 报销事由 | 行政支出 |
| 费用类型 | 其它 |

These are workflow defaults, not universal accounting policy. Prefer an explicit user instruction or a clearly matching organization category.

## 2. Source priority and field mapping

Use sources in this priority order when they agree:

1. explicit user-authored instruction;
2. visible transaction or invoice content;
3. WeChat voice-message transcript;
4. file metadata or filename hints.

Escalate instead of silently choosing when higher-priority evidence conflicts with financial proof.

| Target field | Rule |
| --- | --- |
| 报销类型 | Select by expense nature; observed administrative default is `其它` |
| 报销事由 | State the business purpose; observed value is `行政支出` |
| 费用类型 | Select the closest category; observed fallback is `其它` |
| 发生时间 | Use the date supported by the expense evidence or explicit instruction |
| 费用金额 | Sum only included, verified expenses; use two decimal places |
| 费用说明 | Extract concise keywords from invoices or screenshots, one expense per line |
| 附件 | Upload evidence that proves each included expense |

Do not infer a completed payment solely from a cart, order, quotation, or unpaid invoice screenshot.

## 3. Expense-description format

Use one line per expense. Prefer the shortest form that remains auditable:

`[date or month] [payee/person] [item or purpose] [amount]`

Examples:

```text
7.23 办公耗材 20.00
7月 快递费 606.24
8.04 软件服务 14.48
```

Include a person or payee only when visible in the evidence or explicitly provided. Preserve meaningful service names, but omit irrelevant chat text, marketing copy, balances, and masked account fragments.

For multiple expenses:

- keep the order chronological when practical;
- use consistent decimal formatting;
- ensure every line's amount is included exactly once in the total;
- do not merge distinct expenses when doing so would make evidence matching unclear.

## 4. Attachment rules

Acceptable evidence includes:

- invoices or receipt images;
- payment-success screenshots;
- transaction records;
- tickets or other records that show the expense;
- supporting screenshots that connect the purchase to the stated purpose.

Check each attachment for:

- relevant date;
- amount;
- merchant, payee, or expense subject;
- payment or expense status when applicable;
- correspondence with one or more description lines.

Exclude:

- unrelated screenshots;
- duplicates;
- failed, cancelled, refunded, or unpaid transactions unless the user explains why they belong;
- files that expose unnecessary sensitive data when a safer supporting file is available.

## 5. Validation checklist

Before upload:

- Every ledger row has a reliable date and amount.
- The same transaction is not represented twice.
- The sum has been recalculated independently.
- The chosen files are the intended evidence.

Before submit:

- The live total equals the ledger total.
- The Chinese uppercase amount shown by the form is plausible for that total.
- The occurrence date matches the agreed rule.
- The description lines cover all and only included expenses.
- The attachment count and filenames match the prepared list.
- Required fields contain no placeholder text.

After submit:

- A new `报销` record is visible.
- The record summary matches the intended type and purpose.
- The status is `审批中`.

## 6. Ambiguity and exception rules

Ask the user before continuing when:

- multiple dates exist but the form accepts one date and no selection rule is known;
- the evidence total differs from the user-stated amount;
- the same amount/date/payee combination appears more than once;
- the expense type is not reasonably classifiable;
- a screenshot omits the amount or completed-payment state;
- an attachment contains a different person's or company's transaction without explanation;
- a warning indicates possible duplicate reimbursement.

If submission outcome is uncertain, inspect the approval list first. Never submit a second time merely because the immediate refresh failed.
