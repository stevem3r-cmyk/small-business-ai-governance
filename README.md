# AI governance for small businesses

A free workspace that your AI assistant runs for you. It keeps a register of the AI tools your
company uses, rates the risks, drafts your staff rules, runs a monthly check and a quarterly
review, and tracks the AI rules that reach small businesses in Canada.

You stay in charge: the assistant drafts, you approve, then it acts.

It works with Claude, Microsoft Copilot, ChatGPT, Codex, Cursor or any AI agent that can read and
write files in a folder. Everything is plain Markdown and CSV, so it also works with no AI at all.

## Who it's for

A company of roughly five to a hundred people that uses AI and has no compliance department.
Often the trigger is a customer questionnaire, an insurer or a partner asking how you keep your
AI use under control. Software companies and non-software companies get asked the same questions.

## Get started

**With an AI agent that works in a folder** (Claude Code, the Claude desktop app with a folder
added, Codex, Copilot, Cursor):

1. Download this repository (green **Code** button, then **Download ZIP**) and unzip it.
2. Open the folder in your agent.
3. Say: *"Read AGENTS.md and set up the workspace for my company."*

The assistant interviews you, fills in the registers as you confirm each entry, and tells you
when the first monthly check is due.

**In the Claude app, as a skill:** zip the folder `skills/ai-governance-workspace` (the folder
itself at the top of the zip) and upload it under **Customize → Skills**. Then ask Claude to set
up an AI governance workspace.

**With no AI:** open `AGENTS.md` and follow it yourself. The registers open in Excel.

## What's inside

| Path | What it is |
| --- | --- |
| `AGENTS.md` | The assistant's operating instructions. Start here. |
| `STATUS.md` | Where things stand: what's done, what's due, open questions |
| `01-setup/company-profile.md` | The setup interview |
| `02-register/` | AI systems, risks, incidents and reviews, as CSV files |
| `03-rules/ai-rules-for-staff.md` | Seven short rules for staff, to adapt and approve |
| `04-routines/` | Monthly check, quarterly review, new tool request, incident |
| `05-tracker/ai-rules-tracker.md` | AI rules in Canada and the EU, with dates and sources |
| `skills/ai-governance-workspace/` | The same method packaged as an Agent Skill |

## The rules tracker

`05-tracker/ai-rules-tracker.md` lists the AI rules that commonly reach small businesses in
Canada: Quebec's Law 25 on automated decisions and on personal information leaving Quebec,
PIPEDA, the federal privacy bill C-36 now before Parliament, and Ontario's rule on AI in job
postings. It also covers the EU AI Act rules on AI literacy, transparency and high-risk
systems for businesses that sell into Europe. Every row has a source and a date. Corrections and
new rows with a source are welcome as issues or pull requests.

## What this is, and isn't

This is a working method and a set of templates. It is general information, not legal advice.
Using it doesn't certify anything. The structure follows the ingredients of an AI management
system (policy, roles, inventory, risk, incidents, review) that ISO/IEC 42001 is built around,
but it doesn't reproduce the standard, and Azimyn isn't affiliated with ISO.

## Want the finished documents?

The [Azimyn starter pack](https://azimyn.com/pack?utm_source=github&utm_medium=social&utm_campaign=workspace)
(US$49) adds what takes the longest to write well: a ready-to-sign AI policy, an Excel register
with a library of 45 common risks and safeguards, a worked example for a 40-person contractor,
fillable forms, and model answers to 50 questions customers ask about AI. There's also a
[free readiness check](https://azimyn.com/check?utm_source=github&utm_medium=social&utm_campaign=workspace)
that scores your gaps in ten minutes.

## Credits and licence

The idea of a plain folder that an agent operates comes from
[Interpretable Context Methodology](https://github.com/RinDig/icm-architect) and from
[llm-iso27001](https://github.com/kriss-b/llm-iso27001), which runs an ISO 27001 system the same
way. No code or text was copied from either.

MIT licence: use it, change it, sell services with it. Keep the licence notice.

Made by Stephen McCormick ([Azimyn](https://azimyn.com?utm_source=github&utm_medium=social&utm_campaign=workspace)),
British Columbia, Canada. Written with Claude, an AI model, and reviewed by Stephen before
publication.
