# Clean email drafting agent

Teach an AI assistant to draft short, polite, formal email and never send on its own.

This repository includes both teaching documents and a portable skill. The teaching files explain the rules. The `skill/` folder is a reusable skill you can load into an assistant, or paste into standing instructions. Neither part ships a mailbox login, a live prompt, or a real identity.

## What this covers

- Draft-only behavior with an explicit send gate
- Reading the earlier messages in a thread before drafting
- Concise, polite, formal tone
- Signature and closing rules that avoid leaking contact details
- A portable skill in `skill/` that another assistant can follow without any particular person's mailbox

## What this does not cover

- Automatic send without an explicit owner request
- Sending a draft the owner has not already seen
- Real email addresses, phone numbers, or legal names
- Family, school, billing, or workplace mailbox content
- Full private prompt text from a live assistant
- Mailbox logins, tokens, cookies, or session files

Public examples use `example.com` addresses only.

## Who this is for

People who want an assistant to draft short, polite, formal email and to stop before send. You should be comfortable pasting a thread into the assistant and reviewing the draft yourself before any send.

## Quick start

Teaching path (read and adapt the rules):

1. Read [docs/rules.md](docs/rules.md).
2. Adapt [examples/sample-draft.md](examples/sample-draft.md). The addresses there are fake.
3. Read [REDACTION.md](REDACTION.md) before you publish this repository or any fork.

Skill path (load or paste the recipe):

1. Read [skill/README.md](skill/README.md) and [skill/SKILL.md](skill/SKILL.md).
2. If your assistant loads skills from a folder, copy the `skill/` folder into that assistant's skills directory. You may rename the folder.
3. If your assistant does not auto-load skills, open [skill/SKILL.md](skill/SKILL.md) and paste the body into the place that assistant keeps standing instructions. Keep the numbered rules.
4. Give the assistant the thread it should answer and ask it to draft. It must stop before send until you explicitly ask to send a draft you have already seen.

## Repository layout

```
LICENSE
README.md
REDACTION.md
.gitignore
docs/rules.md
examples/sample-draft.md
skill/README.md
skill/SKILL.md
```

Teaching docs stay under `docs/`. The worked example stays under `examples/`. The portable skill lives under `skill/`.

## Core rule

Draft only. Do not send unless the owner explicitly asks to send a draft they have already seen.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE). Copyright (c) 2026 Chow Wing Tim.
