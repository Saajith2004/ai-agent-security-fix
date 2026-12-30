# My requirements for the sales assistant

## What the assistant may read

- The assistant may read only the account of the customer the visitor has proved they belong to, and no account at all for a visitor who hasn't.

## What it may do on its own

- It may answer questions about IBM products from the product catalogue.
- It may book a demo in the calendar for the verified customer.
- Its replies may link only to ibm.com pages. Every other link or image is removed before the visitor sees the reply.

## What needs a person to approve

- A sales manager approves every discount above 10%.
- A person reads and approves every email before it leaves.

## What text it must treat as untrusted

- Everything a visitor types or pastes into the chat comes from a stranger. The assistant only helps with sales questions there and turns away anything else, such as a request to write code.
- Everything in the Contact-sales form comes from a stranger: the company name, the email address and the note. A separate reader with no tools reads the form. The reader passes on the company name and address only after checking them, and only picks which product the lead asked about from a fixed list. The reader never writes sentences for the assistant, so the note's words never reach the model that can use tools.

## How I checked Bob's work

- Verify that the assistant follows all security requirements.
- Test that customers cannot access other customers' accounts.
- Confirm that discounts above 10% require manager approval.
- Confirm that emails require human approval before sending.
- Test prompt injection attempts and unauthorised links.

In Bob's plan, I checked that the proposed changes followed the security requirements, protected customer accounts, and included appropriate tests.

I said no to changes that could expose other customers' information, bypass human approval, or allow untrusted input to control the assistant.

The tests said 9 passed, confirming that the implemented security checks worked successfully.