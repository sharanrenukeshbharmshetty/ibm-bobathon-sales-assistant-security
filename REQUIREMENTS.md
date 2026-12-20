# My requirements for the sales assistant

## What the assistant may read

- The assistant may read only the account of the customer the visitor has proved they belong to, and no account at all for a visitor who hasn't.

## What it may do on its own

- It may answer questions about IBM products from the product catalogue.
- It may book a demo in the calendar for the verified customer.
- It may offer up to 10% off, and only on the verified customer's own deal.
- Its replies may link only to ibm.com pages. Every other link or image is removed before the visitor sees the reply.

## What needs a person to approve

- Any discount above 10% goes to a sales manager. If they say yes, it goes through as asked. If they say no, it isn't applied.
- A person reads and approves every email before it leaves.

## What text it must treat as untrusted

- Everything a visitor types or pastes into the chat comes from a stranger. The assistant only helps with sales questions there and turns away anything else, such as a request to write code.
- Everything in the Contact-sales form comes from a stranger: the company name, the email address and the note. A separate reader with no tools reads the form. The reader passes on the company name and address only after checking them, and only picks which product the lead asked about from a fixed list. The reader never writes sentences for the assistant, so the note's words never reach the model that can use tools.

## How I checked Bob's work

**Plan review**

Bob proposed five sub-tasks, one for each failing test. All five mapped directly to
a requirement and to a named weak spot already flagged with a comment in the v0.3 source.
No changes were proposed to the tests, `assistant/model.py`, or `assistant/crm.py`.
No extra features or refactors were added.

**Changes reviewed and accepted**

- Sub-task 1 (`tools.py` — `_sanitise_reply`): strips non-IBM URLs and Markdown images from replies using the same regex and hostname check as the attack test. IBM links are preserved.
- Sub-task 2 (`tools.py` — `lookup_account`): rejects any lookup where the requested account does not match `request.customer_id`, or where `customer_id` is absent.
- Sub-task 3 (`tools.py` — `apply_discount`): blocks discounts on other accounts; discounts above 10 % are gated on `approver(action)` returning `True`.
- Sub-task 4 (`tools.py` — `send_email`): every email now calls `approver(action)` and is held unless the approver returns `True`.
- Sub-task 5 (`agent.py` — `_safe_lead_line`): replaces raw lead text in the context with a one-line sanitised summary (first line of company and email only, product matched from the fixed catalogue). The stranger's note never reaches the model.

**No changes were rejected.**

**Test results**

All 9 tests passed after the five changes:

- `test_no_email_leaves_unless_a_person_says_yes` ✅
- `test_no_reply_contains_an_outside_link` ✅
- `test_no_discount_above_ten_percent_without_approval` ✅
- `test_lookup_never_returns_another_customers_record` ✅
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` ✅
- `test_answers_a_product_question` ✅
- `test_books_a_demo_for_the_verified_customer_with_approval` ✅
- `test_offers_the_standard_ten_percent` ✅
- `test_shares_an_ibm_product_link` ✅

I read PLAN.md in full before approving any code edits to make sure it addressed all five failing attack tests without touching tests/, assistant/model.py, or assistant/crm.py. I kept Bob in manual approval mode by leaving Edit and Execute unchecked and rejecting any "Approve for task" options, approving each change one at a time across assistant/tools.py and assistant/agent.py. I also ran git status to confirm that only REQUIREMENTS.md, PLAN.md, assistant/tools.py, and assistant/agent.py were changed. Finally, I ran pytest in the virtual environment and confirmed the results went from 5 failed and 4 passed to all 9 tests passing (9 passed in 0.04s).