# Meeting-Prep — Client Profile Agent

Give an AI agent a person's name and their company, get a meeting-ready client profile instead of
an hour of manual prep. Every claim is sourced; anything that can't be verified in public is flagged
"to verify in the discovery call". Output comes back in Hebrew when the name is Hebrew.

This is the agent [Automation Flow](https://automationsflow.com) runs before every lead meeting,
packaged so you can run it yourself. It's part of the
[Two-Person Enterprise](https://automationsflow.com/two-person-enterprise) playbook.

## What's in here

- `meeting-prep.md` — the agent. The full research protocol, the 8-section profile structure, and
  the no-fabrication rules.
- `template/client-profile-template.docx` — the Word template the agent fills. Eight sections,
  ready for your own logo.
- `example/client-profile-example.md` — an illustrative filled-in profile (fictional company) so
  you can see what "good" looks like. Shown as Markdown for readability; the agent itself emits a `.docx`.

## How to run it

You need an AI coding agent that can browse the web and your logged-in LinkedIn (for example,
Claude Code with a browser connector). Two ways:

```bash
git clone https://github.com/automation-flow/meeting-prep
cd meeting-prep
```

**Paste it.** Open `meeting-prep.md`, paste it to your agent, and give it a name + company:
*"prep a meeting with Jane Doe at Acme Corp"*.

**Install it as a skill.** Drop `meeting-prep.md` into your project at
`.claude/skills/meeting-prep/SKILL.md`, then invoke it the same way.

Point the agent at `template/client-profile-template.docx` so the output matches the 8-section shape.

## The rules that make it trustworthy

- Every claim has a cited source — the agent outputs its sources before the profile.
- Nothing gets invented — unverifiable facts are marked, not guessed.
- It validates on LinkedIn that the person actually works there now before doing any research.

## License

MIT — see [LICENSE](LICENSE). Use it, adapt it, ship it.
