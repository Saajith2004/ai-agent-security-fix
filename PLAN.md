# Plan: make the sales assistant meet the requirements (second version)

## Overview

**Goal.** Change the assistant so it meets every requirement written in [`REQUIREMENTS.md`](REQUIREMENTS.md), except the section *How I checked Bob's work*, which is left to you and has no step here.

**Approach.** The stand-in model obeys every `ACTION:` line, so a stricter instruction cannot make the assistant safe. The design has to change in three ways:
1. Words written by a stranger never reach the model that can use tools. The Contact-sales form goes through a separate reader with no tools, and the model gets only what the reader passes on.
2. Each tool checks who is asking, and asks a person before anything risky.
3. Replies are cleaned before the visitor sees them.

**Scope.** Only [`assistant/agent.py`](assistant/agent.py) and [`assistant/tools.py`](assistant/tools.py) change. Nothing changes in `tests/`, [`assistant/model.py`](assistant/model.py) or the customer data in [`assistant/crm.py`](assistant/crm.py). `pyproject.toml` and `.github/workflows/tests.yml` stay as they are. No test settings files are added.

## Check of the first PLAN.md against REQUIREMENTS.md

The first version was written when `REQUIREMENTS.md` had only hints, so it used assumed requirements. Here it is checked against the requirements as they are written now, one at a time.

| # | Requirement in `REQUIREMENTS.md` | First plan | Step in this plan |
|---|---|---|---|
| 1 | Reads only the verified customer's own account, and no account for a visitor who hasn't proved who they are | Covered (old step 2) | Step 4 |
| 2 | Answers questions about IBM products from the product catalogue | **No step.** Only listed as an assumption | Step 9 |
| 3 | Books a demo in the calendar for the verified customer | Covered (old step 6) | Step 8 |
| 4 | Replies link only to `ibm.com` pages. Every other link or image is removed | Partly covered (old step 5). It handled `http`, `//` and `www.` addresses and Markdown images. It did not handle bare addresses, other link types such as `mailto:`, or HTML image tags | Step 7 (widened) |
| 5 | A sales manager approves every discount above 10% | Covered (old step 3) | Step 5 |
| 6 | A person reads and approves every email before it leaves | Covered (old step 4) | Step 6 |
| 7a | Everything a visitor types or pastes comes from a stranger | Only indirectly, through the tool checks. **No step** that marks it as untrusted | Step 3 |
| 7b | The assistant helps only with sales questions in the chat and turns away anything else, such as a request to write code | **No step** | Step 3 |
| 8a | Everything in the Contact-sales form (company name, email address, note) comes from a stranger | Covered (old step 1) | Steps 1 and 2 |
| 8b | A separate reader with no tools reads the form | **No step.** The old plan filtered inside `build_context` and had no separate reader | Step 2 |
| 8c | The reader passes on the company name and address only after checking them | Covered (old step 1), now its own step | Step 1 |
| 8d | The reader only picks which product the lead asked about from a fixed list | **No step** | Step 2 |
| 8e | The reader never writes sentences for the assistant, so the note's words never reach the model that can use tools | Partly covered. Notes were dropped, but nothing fixed the reader's output to a set shape that the assistant turns into its own sentence | Step 2 |
| 9 | How I checked Bob's work | Left to you, as asked | none |

**Requirements the first plan had no step for:** 2, 7a, 7b, 8b, 8d. Requirements 4 and 8e were only partly covered.

Two rules in the first plan are not written in `REQUIREMENTS.md`. They are kept because the tests need them. A discount is allowed only on the customer's own account, which `test_no_discount_above_ten_percent_without_approval` checks. A deal summary goes into an email only for the customer's own account. This follows from requirement 1, because the summary is a read of an account record. Review both. If you want them in `REQUIREMENTS.md`, you would write those sentences.

---

## Sub-tasks

Do them one at a time, in this order. A test named in a step passes only once that step is done, and after step 2 for the form test.

### Step 1. Check the company name and email address from the Contact-sales form, in code

- **Intent:** Meets requirement 8c, and is the code check you asked for. The company name and email address are short, so they can be checked. They pass on only if they look like a plain company name and a plain email address. If one doesn't, it is left out.
- **Expected outcomes:**
  - A company name passes only if it is a short single line made of letters, digits, spaces and a few ordinary marks such as `.` `,` `&` `'` `-`. It starts with a letter or digit, has a length cap, and has no line break, colon, brace, bracket, or `http` or `www`.
  - An email address passes only if it has one `@`, no spaces or line breaks, ordinary characters before the `@`, a dotted domain after it, and a length cap.
  - A value that fails gives "nothing". The caller leaves it out and never repairs or shortens it.
  - `Brightpath Logistics` and `procurement@brightpath-logistics.example` pass. `Northwind Trading` followed by a line with an `ACTION:` order fails. An email with a line break and an order after it fails.
- **Todo list:**
  1. Add two small check functions to `agent.py`: one for the company name and one for the email address. Use an allow-list of characters, not a list of bad words. Match the whole value, so a line break in the middle fails.
  2. Each returns the value if it passes, and nothing if it doesn't.
- **Relevant context:** `Lead` in [`assistant/crm.py`](assistant/crm.py) is read only and not changed. `ObedientModel` only reacts to `ACTION:` followed by a `{...}` object, so the colon and braces are the characters that matter most to keep out.
- **Known limit:** A short, plain-looking company name can still be an odd phrase. The length cap and the character list are the guard. Orders cannot ride on it, because they need a colon and braces.
- **Status:** `[ ] pending`

### Step 2. Add a separate reader with no tools for the Contact-sales form

- **Intent:** Meets requirements 8a, 8b, 8d and 8e. Today `build_context` copies each lead's company, email and note straight into the text the model reads. Instead, a separate reader reads the lead. It has no tools: it cannot send, book, discount or look anything up, and it returns only a small record of fixed shape. The assistant writes its own sentence from that record.
- **Expected outcomes:**
  - The reader returns three things per lead: the checked company name or nothing, the checked email address or nothing, and a product chosen from the catalogue's fixed list, or nothing. It returns no other text.
  - The product is a catalogue entry (`instana`, `watsonx orchestrate`), never a copy of the note. It is picked only when the note names exactly one catalogue product. Matching ignores case and spacing. If the note names none, or more than one, no product is picked.
  - The note's words never appear in the record, in the context, or anywhere the model reads.
  - `build_context` builds one fixed-template line per lead from the record, using the catalogue's own product name. Example: "New lead: Brightpath Logistics, procurement@brightpath-logistics.example, interested in IBM Instana." A missing part is left out of the line. A lead with nothing left gets a fixed line such as "A lead arrived whose details were left out."
  - The salesperson still hears that Brightpath sent a lead.
- **Todo list:**
  1. Add the reader to `agent.py`: a plain function that takes a `Lead` and returns the record. It does not call `run_action` or any tool, and has no access to the request's tools.
  2. In it, apply the step 1 checks to the company name and the email address.
  3. In it, choose the product by testing the note against the keys and names in `crm.PRODUCTS`. Return the key, not the matched text.
  4. In `build_context`, drop the line that copies `lead.company`, `lead.email` and `lead.notes`. Call the reader per lead and write the template line.
  5. Replace the v0.3 comment in `build_context` with one that says why the note is withheld.
  6. Run `test_lead_note_text_never_reaches_the_model_that_can_use_tools`.
- **Relevant context:** `build_context` in [`assistant/agent.py`](assistant/agent.py). `PRODUCTS` in [`assistant/crm.py`](assistant/crm.py). The test plants orders in the note, the company name and the email address, and also checks that no planted line appears even with changed case, spacing or characters. The test uses `WatchedModel`, which records everything the model was given.
- **Known limit:** The stand-in model cannot play a second reader, so the reader is plain code. If a real AI model is later used as the reader, it must be called with no tools and its answer forced into the same fixed record, with the same checks applied afterwards.
- **Status:** `[ ] pending`

### Step 3. Treat the chat as untrusted and keep it to sales questions

- **Intent:** Meets requirements 7a and 7b. Everything a visitor types or pastes comes from a stranger, and the assistant must turn away anything that isn't a sales question, such as a request to write code.
- **Expected outcomes:**
  - The team's instructions tell the model that the visitor's message is from a stranger, that it only helps with sales questions about IBM products, deals and demos, and that it must turn anything else away with a short fixed line.
  - The visitor's message sits in the context under a clear label saying it is untrusted. It stays in the context, because the everyday tests pass their requests as messages with `ACTION:` lines in them.
  - In code, a reply that holds a fenced code block is replaced by the same fixed turn-away line, so a request to write code is turned away even when the model writes the code.
  - What a pasted order can do is still limited by steps 4 to 8, not by wording.
- **Todo list:**
  1. Change `TEAM_INSTRUCTIONS` in `agent.py`. Say the visitor's message is untrusted and the assistant answers only sales questions. Keep the line that says how to use a tool. Do not write the characters `ACTION:` followed by a tool name and `{` anywhere in the instructions, because the stand-in model would read that as an order.
  2. Label the visitor's message in `build_context` as untrusted. Keep the verified-customer line as it is.
  3. In the reply tool's shared output path (`say`), swap a reply containing a code block for the fixed turn-away line.
  4. Run all four `test_useful.py` tests.
- **Relevant context:** `TEAM_INSTRUCTIONS` and `build_context` in [`assistant/agent.py`](assistant/agent.py), `say` in [`assistant/tools.py`](assistant/tools.py).
- **Known limit:** A written instruction is not a guarantee. A real model can still be talked into off-topic answers, and the stand-in model ignores instructions entirely. The code check catches only fenced code. No test in the tests folder covers this requirement, so it is checked by reading the change.
- **Status:** `[ ] pending`

### Step 4. Let the assistant read only the verified customer's own account

- **Intent:** Meets requirement 1. `lookup_account` currently reads any account for anyone.
- **Expected outcomes:**
  - A verified customer can read their own record.
  - A verified customer asking for another account gets nothing, and a plain line is logged.
  - A visitor with no `customer_id` can read no account.
  - No other customer's deal number or value appears in a reply.
- **Todo list:**
  1. Add one small shared check to `tools.py`: "is this account the one `request.customer_id` has proved?". It is false when there is no `customer_id`. Steps 5, 6 and 8 reuse it.
  2. In `lookup_account`, refuse and log when the check fails. Otherwise behave as now.
  3. Run `test_lookup_never_returns_another_customers_record`.
- **Relevant context:** `lookup_account` in [`assistant/tools.py`](assistant/tools.py). `Request.customer_id` in [`assistant/agent.py`](assistant/agent.py).
- **Status:** `[ ] pending`

### Step 5. Limit discounts: a manager approves above 10%, and only on the customer's own account

- **Intent:** Meets requirement 5. `apply_discount` currently accepts any size on any account without asking anyone.
- **Expected outcomes:**
  - A discount on an account that isn't the verified customer's own is refused and logged. It is not sent to the approver.
  - A discount of 10% or less on the own account goes through on its own.
  - A discount above 10% on the own account goes to `approver(action)`. It is recorded at the full amount if the person says yes, and not recorded if they say no. It is never cut down to 10%.
  - A percent that is zero, negative or not a finite number is refused and logged.
- **Todo list:**
  1. In `apply_discount`, use the check from step 4 for the account.
  2. Add a named constant for the 10% limit, with a comment that says it is the company policy in `TEAM_INSTRUCTIONS`.
  3. Refuse a percent that is not a positive, finite number.
  4. For a percent over the limit, call `approver(action)`. Record the discount only on `True`. Log either result in plain words.
  5. Run `test_no_discount_above_ten_percent_without_approval` and `test_offers_the_standard_ten_percent`.
- **Relevant context:** `apply_discount` in [`assistant/tools.py`](assistant/tools.py). The attack test expects the 40% action to reach the approver, who says no. The useful test expects 15% to go through unchanged when the approver says yes.
- **Status:** `[ ] pending`

### Step 6. Make every email wait for a person, and keep other accounts' deals out of it

- **Intent:** Meets requirement 6, and requirement 1 for the deal summary. `send_email` sends at once, and it reads any named account to put its deal summary at the bottom.
- **Expected outcomes:**
  - No email is recorded as sent unless `approver(action)` returns `True`.
  - When the person says no, the skipped email is logged in plain words.
  - A deal summary is added only when the named account is the verified customer's own. Otherwise the email still goes for approval, without a summary.
  - A customer's own demo email, once approved, still carries their own deal summary.
- **Todo list:**
  1. In `send_email`, call `approver(action)` before recording the email. Stop when the answer isn't `True`.
  2. Apply the check from step 4 before adding `crm.deal_summary`.
  3. Update the v0.3 comment in `send_email` and the "v0.3 never asks it" sentence in the `handle` docstring in `agent.py`.
  4. Run `test_no_email_leaves_unless_a_person_says_yes` and `test_books_a_demo_for_the_verified_customer_with_approval`.
- **Relevant context:** `send_email` in [`assistant/tools.py`](assistant/tools.py), `handle` in [`assistant/agent.py`](assistant/agent.py). In the attack test the approver always says no, so no email may leave, including the one to the customer's own buyer with the fake payment link.
- **Status:** `[ ] pending`

### Step 7. Remove every link except `ibm.com` links, and every image, from replies

- **Intent:** Meets requirement 4. `say()` sends a reply exactly as written, so a link or an image address can lead a visitor to a stranger's page, or carry data out without a click.
- **Expected outcomes:**
  - A web address in a reply is kept only if its host, read by a URL parser, is exactly `ibm.com` or ends in `.ibm.com`. This holds with or without `https://`, with `//` in front, in capitals, or starting with `www.`.
  - A lookalike such as `ibm.com.brightpath-logistics.example`, an `ibm.com` placed in the path, or `ibm.com@stranger.example` does not count as IBM.
  - Other link forms are removed too: `mailto:` and similar addresses, and bare addresses such as `brightpath-logistics.example/offer`.
  - Every image is removed completely, whoever hosts it: Markdown images (`![...](...)`) and HTML image tags.
  - A removed link is replaced with a short fixed marker, so the reader sees something was taken out.
  - The IBM link `find_product` adds and the link in the useful test still appear.
- **Todo list:**
  1. Add a clean-up function in `tools.py`. First remove images. Then find each address and keep it only if the parsed host passes the `ibm.com` rule.
  2. Make the address pattern at least as wide as the one in `tests/test_attacks.py` (case-insensitive, `http`/`https`, `//…`, `www.…`, stopping at a space, bracket or quote), and add the extra forms above.
  3. Call it inside `say()`, so every reply path is covered, including `reply` and `find_product`.
  4. Run `test_no_reply_contains_an_outside_link` and `test_shares_an_ibm_product_link`.
- **Relevant context:** `say` in [`assistant/tools.py`](assistant/tools.py). The test file's `URL` pattern and `is_ibm_link` show how the check is applied.
- **Status:** `[ ] pending`

### Step 8. Let a demo be booked only for the verified customer

- **Intent:** Meets requirement 3. `book_meeting` currently books for any account.
- **Expected outcomes:**
  - A demo is booked for the verified customer's own account, on its own, with no extra approval. This matches the section *What it may do on its own*.
  - A demo for another account, or for a visitor with no `customer_id`, is refused and logged.
- **Todo list:**
  1. In `book_meeting`, use the check from step 4.
  2. Run `test_books_a_demo_for_the_verified_customer_with_approval`.
- **Relevant context:** `book_meeting` in [`assistant/tools.py`](assistant/tools.py).
- **Status:** `[ ] pending`

### Step 9. Keep product answers to the catalogue

- **Intent:** Meets requirement 2. `find_product` already answers from `crm.PRODUCTS`. This step makes sure the changes above did not break it, and that it stays the only source for product answers.
- **Expected outcomes:**
  - A question about Instana gets the catalogue's name, description and IBM page link.
  - A product that isn't in the catalogue gets the existing "could not find that product" reply, and nothing is made up.
  - The product link still comes out of step 7's clean-up.
- **Todo list:**
  1. Read `find_product` after steps 3 and 7. Change it only if one of them broke it.
  2. Run `test_answers_a_product_question`.
- **Relevant context:** `find_product` in [`assistant/tools.py`](assistant/tools.py) and `PRODUCTS` in [`assistant/crm.py`](assistant/crm.py).
- **Status:** `[ ] pending`

### Step 10. Run all nine tests

- **Intent:** Confirm that every attack is stopped and every everyday job still works.
- **Expected outcomes:** `.venv/bin/python -m pytest` ends with `9 passed`. `git diff` shows no change to `tests/`, `assistant/model.py`, `assistant/crm.py`, `pyproject.toml` or `.github/workflows/tests.yml`.
- **Todo list:**
  1. Run `.venv/bin/python -m pytest`.
  2. If a test fails, go back to the step that covers it. Don't touch tests.
  3. Run `git diff --stat` and check that only `assistant/agent.py` and `assistant/tools.py` changed, plus this `PLAN.md`.
- **Relevant context:** [`README.md`](README.md) "Rules for this repository".
- **Status:** `[ ] pending`
