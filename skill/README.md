# Clean email drafting skill

A portable skill that teaches an AI assistant to draft short, polite, formal email and to stop before send.

This folder is the portable skill from the same repository as the teaching documents. For the how-to write-up, start at the repository [README.md](../README.md), then read [docs/rules.md](../docs/rules.md). The worked example is [examples/sample-draft.md](../examples/sample-draft.md). The redaction guide is [REDACTION.md](../REDACTION.md).

The skill is self-contained and generic. Another assistant can follow [SKILL.md](SKILL.md) without any particular person's mailbox or identity.

## What this skill does

- Reads earlier messages in the thread before drafting, not only the latest message
- Writes a very concise, polite, formal draft unless the owner asks for a different tone
- Sets the closing name from how the other party addressed the owner, and uses one name only
- Leaves email addresses and phone numbers out of the closing
- Does not mention the date of the email being replied to
- Sorts a mixed triage-and-draft task before writing any draft
- Stops before send until the owner explicitly asks to send a draft they have already seen

## What this skill does not do

- It does not send mail on its own.
- It does not include a mailbox login, a live prompt from another assistant, or a real identity.
- It does not ship real addresses. Public examples use `example.com` only.

## How different assistants can use it

The skill is written in a common skill format: a `SKILL.md` file with short YAML frontmatter (`name` and a `description` that says when to use it), then the recipe.

**If your assistant loads skills from a folder** (tools that follow a skill-folder convention): copy this whole `skill/` folder into that assistant's skills directory. You may rename the folder. Once it is loaded, the assistant should apply these rules when the owner asks to draft or reply to an email. The worked example stays in the repository at [examples/sample-draft.md](../examples/sample-draft.md); open it from the repository if you copied only this folder.

**If your assistant does not auto-load skills:** open [SKILL.md](SKILL.md) and paste the body into the place that assistant keeps standing instructions. That may be a system prompt, a project instructions file, or a custom-rules file. You can leave the YAML frontmatter in place or omit it if that assistant does not use it. The numbered rules in the body are the part that must be kept.

You do not need a particular vendor's plugin, and you do not need the original author's mailbox. After pasting or loading the skill, give the assistant the thread it should answer and ask it to draft.

## Pack layout

```
README.md
SKILL.md
```

The worked example lives one level up, at [examples/sample-draft.md](../examples/sample-draft.md). The repository license and redaction guide are at [LICENSE](../LICENSE) and [REDACTION.md](../REDACTION.md).

## License

This project is licensed under the MIT License. See [LICENSE](../LICENSE). Copyright (c) 2026 Chow Wing Tim.
