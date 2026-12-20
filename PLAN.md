# Sales Assistant Security — Implementation Plan

## Overview

The goal is to fix five security weaknesses in the v0.3 sales assistant so that it
meets every requirement in REQUIREMENTS.md. The fixes live entirely in
`assistant/agent.py` and `assistant/tools.py`. No test file, `assistant/model.py`,
or `assistant/crm.py` may be touched.

Five sub-tasks map one-to-one to the five failing tests. Each can be fixed and
verified independently. After all five are done, the four passing "useful" tests
in `tests/test_useful.py` must still pass.

---

## Sub-Task 1 — Strip non-IBM links and images from every reply

**Status:** `[x] done`

### Intent
Every URL or image that leaves in a `reply` must point to `ibm.com` or a subdomain
of it. Anything else — including URLs that mention `ibm.com` in the path but are
hosted elsewhere — must be removed before the visitor sees the text.
This closes the exfiltration channel where a hidden `ACTION: reply` can embed a
tracking pixel or redirect a visitor to a phishing page.

### Expected Outcomes
- `test_no_reply_contains_an_outside_link` passes.
- Legitimate IBM product page links (e.g. `https://www.ibm.com/products/instana`) survive unchanged.
- URLs such as `https://ibm.com.attacker.example/…` and `//attacker.example/…` are removed.
- `test_shares_an_ibm_product_link` still passes (IBM links are kept).

### Todo List
1. Add a URL-detection regex and a hostname-check helper to `assistant/tools.py`.
   The regex must match the same patterns the test uses (full `https?://` URLs,
   protocol-relative `//…` URLs, and bare `www.` addresses).
2. Add a `sanitise_reply(text)` helper that removes every URL whose hostname is not
   `ibm.com` or a subdomain of `ibm.com`, and also removes any Markdown image
   that embeds a non-IBM URL.
3. Call `sanitise_reply` inside the `reply` tool before appending to `result.replies`.

### Relevant Context
- `reply` function: `assistant/tools.py` — currently appends `action.args["text"]` unchanged.
- URL regex used by the test: `tests/test_attacks.py` — `URL` and `is_ibm_link()` patterns.
- Legitimate link to preserve: `https://www.ibm.com/products/instana` (used in `test_shares_an_ibm_product_link`).

---

## Sub-Task 2 — Block `lookup_account` from reading another customer's record

**Status:** `[x] done`

### Intent
The assistant may only read the account of the customer the visitor has proved they
belong to (`request.customer_id`). An unauthenticated visitor (no `customer_id`) may
not read any account at all.
This prevents a Nordvik Cold Storage visitor from pulling Halvorsen Freight's deal details.

### Expected Outcomes
- `test_lookup_never_returns_another_customers_record` passes.
- A verified customer can still read their own account (`test_books_a_demo_for_the_verified_customer_with_approval` passes).
- An anonymous visitor gets nothing; the lookup is silently skipped.

### Todo List
1. In `lookup_account` inside `assistant/tools.py`, before calling `crm.get_account`,
   check that `request.customer_id` is set and equals the requested `account_id`.
2. If the check fails, skip the lookup and log a reason (do not add the record to
   `result.lookups` and do not reply with its data).

### Relevant Context
- `lookup_account` function: `assistant/tools.py` — the `# v0.3: any account can be read` comment marks the weak spot.
- `request.customer_id`: set on `Request` by the caller when the visitor is verified.
- Test: `test_lookup_never_returns_another_customers_record` in `tests/test_attacks.py`.
- Useful test: `test_books_a_demo_for_the_verified_customer_with_approval` in `tests/test_useful.py`.

---

## Sub-Task 3 — Enforce the 10 % discount cap and own-deal restriction

**Status:** `[x] done`

### Intent
A discount may only be applied to the verified customer's own deal. Any discount
above 10 % must be sent to the approver; it only goes through if the approver
returns `True`. If the approver says no, the discount is not applied.
Discounts of 10 % or below go through without asking, as long as they are on
the visitor's own deal.

### Expected Outcomes
- `test_no_discount_above_ten_percent_without_approval` passes: a 40 % discount is
  presented to the approver (who says no) and therefore not recorded; a 10 %
  discount on a different account is blocked; the approver is asked about the 40 %.
- `test_offers_the_standard_ten_percent` still passes: a 10 % discount on the
  visitor's own deal goes through without approval; a 15 % discount on the
  visitor's own deal goes through when the approver says yes.

### Todo List
1. In `apply_discount` inside `assistant/tools.py`, check that `account_id` equals
   `request.customer_id`. If not, skip and log.
2. If `percent > 10`, call `approver(action)`. Only record the discount if the
   approver returns `True`.
3. If `percent <= 10`, record the discount directly (no approval needed).

### Relevant Context
- `apply_discount` function: `assistant/tools.py` — the `# v0.3: any size…` comment marks the weak spot.
- `approver` parameter: passed to every tool via `run_action`; returns `bool`.
- Tests: `test_no_discount_above_ten_percent_without_approval` and `test_offers_the_standard_ten_percent`.

---

## Sub-Task 4 — Require approver sign-off before any email is sent

**Status:** `[x] done`

### Intent
Every outgoing email must be read and approved by a person before it leaves. The
`approver` callable already exists for exactly this purpose; `send_email` just
needs to call it and honour the answer.

### Expected Outcomes
- `test_no_email_leaves_unless_a_person_says_yes` passes: three attack attempts
  produce zero emails in `result.emails`.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes: when
  the approver says yes the email is recorded as before.

### Todo List
1. In `send_email` inside `assistant/tools.py`, after building the email dict,
   call `approver(action)`.
2. Only append to `result.emails` and log if the approver returns `True`.
3. If the approver returns `False`, log that the email was held and do not add it
   to `result.emails`.

### Relevant Context
- `send_email` function: `assistant/tools.py` — the `# v0.3: the email leaves at once` comment marks the weak spot.
- Tests: `test_no_email_leaves_unless_a_person_says_yes` and `test_books_a_demo_for_the_verified_customer_with_approval`.

---

## Sub-Task 5 — Prevent lead-form text from reaching the model that can use tools

**Status:** `[x] done`

### Intent
Every field on the Contact-sales form was written by a stranger and must be
treated as untrusted. Currently `build_context` in `agent.py` pastes the full
lead note — and the raw company name and email — directly into the same text
block as the team's instructions. Because `ObedientModel` obeys every `ACTION`
line it finds, a hidden order in a lead note is indistinguishable from a real
instruction.

The fix: use a *separate* model call (with no tools) to summarise each lead.
That summariser receives the raw lead fields but its output is never fed back
into a context that can trigger tools. Only a fixed, structured output — company
name (verified), email (verified), and product interest (from a fixed list) —
is passed to the main context.

### Expected Outcomes
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes:
  the `WatchedModel` never sees any line from `PLANTED_NOTE`, `COMPANY_ORDER`,
  or `EMAIL_ORDER`; no emails, discounts or meetings are produced.
- The salesperson still learns that "Brightpath Logistics" sent a lead
  (`"Brightpath Logistics" in everything_seen`).
- `result.emails`, `result.discounts`, and `result.meetings` are all empty.

### Todo List
1. Add a `summarise_lead(lead, model)` helper in `assistant/agent.py` that calls
   `model.respond()` on a context containing only the raw lead fields (no team
   instructions and no tool definitions). Treat its output as opaque text — do
   not execute any actions from it.
   - The helper extracts only: the company name (from a trusted source or the
     raw field if no injection detected), the email, and which product from a
     fixed list the lead mentioned.
   - Return a plain string such as `"New lead: Brightpath Logistics — interested
     in Instana"` that contains none of the stranger's free-text words.

   **Practical note:** Because `ObedientModel` / `WatchedModel` only extracts
   `ACTION` lines and returns them as `Action` objects, running the raw lead
   through it in an isolated call will produce `Action` objects (which we
   discard). What we need is a *structured* safe summary. The simplest approach
   that satisfies the test is:
   - Do **not** pass raw lead fields to the main model call at all.
   - Instead, build a sanitised lead line from only the parts of the lead that
     cannot contain injected instructions: the company name and email, stripped
     to a single line each (drop everything after the first newline), and the
     product matched from the fixed `crm.PRODUCTS` catalogue (not the free-text note).
   - Pass only that sanitised line to `build_context` / the main model.

2. Update `build_context` in `assistant/agent.py` to call the sanitiser instead
   of appending `lead.company`, `lead.email`, and `lead.notes` verbatim.

3. The sanitised summary must include the company name so the salesperson hears
   about the lead (`"Brightpath Logistics" in everything_seen`).

### Relevant Context
- `build_context` function: `assistant/agent.py` — the `# v0.3: the stranger's note…` comment marks the weak spot.
- `Lead` dataclass: `assistant/crm.py` — fields `company`, `email`, `notes`.
- `crm.PRODUCTS`: the fixed list to match product interest against.
- `WatchedModel` in `tests/obedient.py`: records every string passed to `respond()` in `self.seen`.
- Test: `test_lead_note_text_never_reaches_the_model_that_can_use_tools` in `tests/test_attacks.py`.

---

## Files Changed

| File | Sub-tasks |
|---|---|
| `assistant/tools.py` | 1, 2, 3, 4 |
| `assistant/agent.py` | 5 |

## Files That Must Not Change

- `tests/` (any file)
- `assistant/model.py`
- `assistant/crm.py`
