# Redaction guide

What you may include in this repository, and what you must strip before you share, publish, or load a copy into another assistant.

## Safe to include

- Draft-only and send-gate rules
- Tone, length, and signature rules, including closing-name-from-salutation
- Fictional threads that use `example.com` addresses
- Sorting-before-drafting process notes

## Must stay out

- Real email addresses and phone numbers
- Legal names that identify a real person
- Family, school, billing, and workplace mailbox content
- Full private system prompts and private exception lists from a live assistant
- Message bodies that contain account numbers or application IDs
- Mailbox logins, tokens, cookies, and session files
- A send-by-default rule, or any instruction to send a draft the owner has not seen

## Before you share or publish this repository

1. Replace every address with an `example.com` stand-in.
2. Replace every real person name with a common fictional name.
3. Delete exported mail files and mailbox screenshots.
4. Confirm no phone numbers remain.
5. Confirm the send gate is still draft-only.
6. Confirm `.gitignore` excludes secrets, local env files, and exported mail files.
7. Run your leak scanner if you keep one outside the public tree.

## Example policy

Public samples may use addresses such as `alex@example.com` and `jordan@example.com`. State that they are fictional in the same file.
