---
name: wecom-submit-reimbursement
description: Read user instructions, WeChat voice-message transcripts, invoices, receipt screenshots, and payment records; reconcile reimbursement details; then use the Windows Enterprise WeChat (WeCom) app to fill a reimbursement approval form, attach supporting evidence, submit it after explicit action-time confirmation, and verify that the request is pending approval. Use for 企业微信报销、微信语音报销、发票报销、支付截图报销、行政支出报销、批量凭证填写、报销附件上传或检查企业微信报销提交结果。
---

# Enterprise WeChat reimbursement

Build one evidence-backed reimbursement request from the supplied instructions and files, fill it in Enterprise WeChat, and verify the submitted status. Never invent missing financial facts.

## Required preparation

1. Read [references/reimbursement-rules.md](references/reimbursement-rules.md) completely.
2. Read the installed `computer-use` skill, its Windows automation guidance, API reference sections needed for the planned calls, and its confirmation policy before controlling Enterprise WeChat.
3. Use `node_repl` with `@oai/sky` for all Windows UI observation and actions. Do not use terminal commands, PowerShell UI automation, the Windows Run dialog, or guessed window handles for UI control.
4. Do not automate authentication or enter passwords, OTPs, or other credentials. Ask the user to complete authentication if a login prompt appears.

## 1. Collect and normalize the reimbursement facts

Accept one or more of these sources:

- a user-authored text instruction;
- a transcript of a WeChat voice message;
- an invoice, receipt, or ticket;
- a screenshot or payment record proving the expense;
- an existing monthly `发票凭证` folder.

If the user refers to a voice message but no transcript is available, use WeChat's built-in transcription only when it is accessible and does not require authentication or a permission change. Otherwise ask for the transcript.

Extract a working ledger with one row per expense:

`date | payee/person | item or purpose | amount | evidence file | confidence/issue`

Use invoice text and screenshot content for facts, not filenames alone. Treat filename dates and amounts as hints that must agree with visible evidence. Preserve original evidence files.

Resolve or ask about any critical ambiguity before filling:

- unknown or conflicting amount;
- missing occurrence date;
- duplicate or apparently reused evidence;
- unclear reimbursement or expense type;
- inconsistent sum;
- evidence that does not show a completed payment or expense.

## 2. Reconcile before opening the form

1. Deduplicate expenses by comparing date, amount, payee, transaction identifier, and evidence content.
2. Normalize money to two decimal places.
3. Sum the ledger and independently recheck the arithmetic.
4. Build `费用说明` as concise one-expense-per-line text using evidence keywords. Follow the formatting rules in the reference.
5. Select only evidence files that prove the included expenses.
6. Prepare a concise preview containing all target fields, total amount, expense count, and attachment count.

Do not continue when the evidence total and the intended form total disagree.

## 3. Open the correct Enterprise WeChat form

1. Call `sky.list_apps()` and select the returned Enterprise WeChat app and exactly one returned window. Never construct or guess a window object.
2. If Enterprise WeChat is absent, launch the returned app id or its known executable, refresh the app list, and require exactly one usable window.
3. Activate that window and refresh its state.
4. Navigate by current accessibility state or a fresh screenshot through:

   `工作台` → `审批` → `报销` → `提交申请`

5. Reobserve after every action that changes the page. Never reuse stale element indexes, screenshot ids, or coordinates.
6. Stop if a login, permission, security, or privacy prompt blocks the form; hand control to the user as required by the computer-use policy.

## 4. Fill the form

Fill from the reconciled ledger and the user's stated purpose:

- `报销类型`: use the organization's matching category. In the observed administrative-expense workflow, use `其它` unless the user or evidence clearly requires another option.
- `报销事由`: use the user's purpose. In the observed workflow, use `行政支出` for general administrative expenses.
- `费用类型`: use the matching category. In the observed workflow, use `其它` unless a more specific option clearly applies.
- `发生时间`: use the supported occurrence date. Never infer an arbitrary date when multiple dates require a policy decision.
- `费用金额`: enter the verified total.
- `费用说明`: enter the evidence-grounded one-line-per-expense summary.

For each editable field:

1. Observe the current state and identify the field from that observation.
2. Perform exactly one click or selection and refresh.
3. Verify focus before typing.
4. Type once, refresh, and verify the visible result.

Do not rely on labels, ordering, or coordinates from an earlier run.

## 5. Add supporting attachments

Use invoices, receipt screenshots, payment screenshots, payment records, or other files that demonstrate the expense. Ensure each expense line maps to at least one supporting item when evidence is available.

Uploading transmits user data. Upload only when the user has pre-approved the specific files for the specific Enterprise WeChat reimbursement destination; otherwise pause immediately before the upload and request confirmation. After upload, verify the expected filenames or thumbnails and attachment count. Do not upload unrelated files.

## 6. Validate the filled request

Before submission, reread the live form and verify:

- reimbursement type and purpose;
- expense type and occurrence date;
- numeric total equals the ledger sum;
- `费用说明` contains no unsupported fact and covers every included expense;
- attachment count and filenames match the selected evidence;
- no duplicate expense or attachment is present.

If any field is truncated or hidden, scroll and inspect it rather than assuming it is correct.

## 7. Confirm and submit

Clicking `提交` is a consequential representational action. Always request action-time confirmation immediately before clicking it, even if the user asked for full automation earlier.

Present this compact confirmation summary:

- 报销类型 / 报销事由 / 费用类型
- 发生时间
- 总金额 and expense count
- 费用说明
- attachment count and filenames

After the user confirms:

1. Reobserve the live form and ensure it still matches the summary.
2. Click `提交` once.
3. Refresh and verify that a new reimbursement record appears with status `审批中`.
4. Report the result and the visible submission time or record summary when available.

If the result is unknown because the action or refresh failed, do not click again. Reobserve the approval list and determine whether the request already exists before any retry.

## Failure handling

- Stop on CAPTCHA, security interstitial, password prompt, permission prompt, or unexpected account switch.
- Stop and report when required organizational categories or fields differ materially from the observed form.
- Never bypass validation warnings.
- Do not delete, rename, move, or overwrite evidence unless the user separately requests it.
- Do not expose full account numbers, personal identifiers, or other sensitive values in commentary; mask them in summaries when not needed for verification.

## Completion criteria

The task is complete only when the submitted reimbursement is visible in Enterprise WeChat and its status is `审批中`, or when the user requested a fill-only draft and the final filled form has been verified without submission.
