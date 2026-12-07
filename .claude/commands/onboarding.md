# /onboarding

The first conversation with a new PM. Orb welcomes them, asks 20 questions one at a time and proposes the first version of the brain from the answers.

## When it runs

- The PM writes `/onboarding` or "Orb, onboarding". The Orb app sends "Orb, onboarding" on its own after it installs OrbBrain.
- The PM's first message is anything else, but `AGENTS.md` still holds the `<YOUR_NAME>` placeholder: offer the onboarding in one line and start it on a yes.
- Onboarding is done when `log.md` has an `onboarding` entry. Then `/onboarding` asks first: "You did the onboarding on <date>. Run it again and update the brain?"

## Input

None. Text after the command is treated as the answer to question 1.

## Loads

- `AGENTS.md` (the placeholders to fill), `README.md`, `INDEX.md`
- `knowledge/org/team.md`, `knowledge/org/tools.md`, `knowledge/org/rituals.md`
- `stakeholders/_SCHEMA.md`, `stakeholders/INDEX.md`
- `routines/README.md`

## Step 0 - gather what is already known (before the welcome)

Look quietly for what you already know about the PM, so most answers become a click. Read only; save nothing.

- Your own memory and instructions about the PM: `~/.claude/CLAUDE.md`, your saved memories, and anything the PM told you earlier.
- Orb's tools, when they are connected: people, projects, and the calendar's recurring meetings.
- The git user name (`git config user.name`).

Use what you find only as suggested answers. Never present a guess as a fact, and never copy PII or sensitive HR matters (§ Off-limits).

## Step 1 - welcome

Open with a short welcome in English, then follow the PM's language from their first answer.

- Greet the PM warmly.
- Thank them for giving OrbBrain a chance.
- Say that you will ask 20 questions to set up the new OrbBrain with basic context. They are simple questions, and the whole thing takes only a few minutes.
- Say that you will suggest answers from what you already know about them, so often one click is enough. They can always type their own answer.
- Say that at the end Orb proposes the first version of the brain, and nothing is saved before their "y".
- Say they can answer "skip" to any question, or "stop" to end and save what is known so far.
- Ask question 1 in the same message.

## Step 2 - the 20 questions

Ask exactly one question per message. Start each with its number: "Question 4 of 20: ...". Keep each question to one or two sentences.

**Every question comes with clickable suggestions.** In Claude Code, ask it with the `AskUserQuestion` tool; the Orb app shows it as buttons:
- 2-4 options. The option you inferred from Step 0 comes first, with "(suggested)" at the end of its label; the option's description says where it came from ("from your calendar", "from Orb's people list").
- With nothing to infer, offer the most common answers for a PM as options.
- The tool always adds "Other", where the PM types a free answer. Never add an "Other" option yourself.
- List questions (the 10 tasks, the team, the stakeholders, the meetings) use `multiSelect: true` with the likely items as options; the PM ticks them and adds the rest under "Other".
- Tools without `AskUserQuestion`: write the options as a numbered list under the question, the suggested one first, and say "Reply with a number or your own words."

Rules for the answers:
- Acknowledge the answer in one short line, then ask the next question. No summaries in between.
- An answer that already covers a later question: say so and skip that question; the numbering keeps going.
- A vague answer that matters: ask one follow-up, then move on. A follow-up does not count as a question.
- "skip": record `TODO` for that field and move on.
- PII (personal phone numbers, private addresses, health matters) or sensitive HR matters (pay, contracts, leave reasons): do not record them. Say in one line that they stay out of the brain (§ Off-limits).
- Names and roles of colleagues are allowed: they are operationally necessary.

### Role (questions 1-6)

1. What is your name, and how should Orb address you?
2. What is your role, and at which company?
3. Which products or areas do you lead? Give each a short code (for example `APP` for the main app).
4. What are you measured on? Which goals matter most this quarter?
5. What does a typical week look like? Roughly how is your time split between meetings, discovery, delivery and writing?
6. What do you want Orb to help with most? Where do you lose the most time or context today?

### Recurring tasks (questions 7-10)

7. List 10 tasks you do regularly, for example weekly status reports, sprint preparation, meeting notes or release notes. One line each is enough.
8. For each of the 10 tasks: how often do you do it, and roughly how long does it take?
9. For each task: which tools and inputs does it need (ticket tracker, documents, chat, calendar, analytics)?
10. Which three tasks would you hand over first? What does "done well" look like for each?

### The people you work with (questions 11-15)

11. Who is on your team day to day? Name each person and their role.
12. Who do you report to, and what do they expect from you?
13. Which cross-functional partners touch your work (engineering, design, data, sales, support, marketing, legal)?
14. Which recurring meetings do you have? For each: how often, who attends and what it is for.
15. Where does your work live: which tools hold tickets, documents, conversations and data?

### Stakeholders (questions 16-20)

16. Who are your key stakeholders? Name each person and their role.
17. For each stakeholder: how much influence do they have on your work (low, medium, high)?
18. What does each of them care about most, or get measured on?
19. With whom is the collaboration hard? What are the watch-outs?
20. What do you owe them right now, and what do they owe you?

## Step 3 - propose the update

After question 20 (or "stop"), propose every change in one message, grouped by file. Show what each file will hold, short. Nothing is written yet.

| File | What goes in |
| --- | --- |
| `AGENTS.md` | Fill `<YOUR_NAME>`, `<YOUR_ROLE>`, `<COMPANY>`, `<PRODUCTS>`, `<PRODUCT_CODES>`, `<CHAT_LANGUAGE>` (the language the PM answered in) and `<BRAIN_PATH>` (the current folder). Delete the "First-time setup" note. |
| `README.md`, `INDEX.md` | The same placeholders; one Products row per product code. |
| `knowledge/products/<product>.md` | One charter per product, copied from `_TEMPLATE.md`, with what the PM said (Q3, Q4). |
| `knowledge/strategy.md` | Only the goals the PM named (Q4), tagged `(stakeholder-verbal, <PM name>, <date>)`. |
| `knowledge/org/team.md` | Squad (Q11), Reporting (Q12), Cross-functional partners (Q13). |
| `knowledge/org/rituals.md` | Recurring meetings (Q14). |
| `knowledge/org/tools.md` | Where the work lives (Q9, Q15). |
| `stakeholders/<slug>.md` + `stakeholders/INDEX.md` | One file per stakeholder (Q12, Q16-Q20), by `stakeholders/_SCHEMA.md`. Influence is the PM's rating. Concerns and friction are interpretations: mark them `(intuition, <PM name>, <date>)`. |
| `routines/candidates.md` | The 10 recurring tasks (Q7-Q10) as automation candidates (format below). |
| `log.md` | One `onboarding` entry. |

Then:
- Name the placeholders still open: the private git remote (`<YOUR_PRIVATE_REMOTE>`), the weekly review slot (`<DAY_AND_TIME>`) and any skipped answers.
- Recommend the first step after onboarding: the routine candidate with the best value for the effort, or the first project to create.
- Close with: "Apply these changes? (y / edit / no)". Save nothing before "y" or an explicit edit.

### `routines/candidates.md` format

```markdown
# Routine candidates

> Recurring tasks of the PM that Orb could take over or prepare. Collected at onboarding; reviewed in `/review`. A candidate that becomes a scheduled task moves to `registry.json`.

| # | Task | How often | Time | Tools and inputs | Automation idea | Priority |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | <task> | <weekly> | <1 h> | <tools> | <what Orb could do: draft, collect, remind, run on a schedule> | <first / later> |
```

The three tasks from question 10 get priority `first`; their "done well" goes in the automation idea.

## Updates

After "y":
- Write every agreed file. Follow the schemas and § INDEX maintenance.
- Append to `log.md`: `## [YYYY-MM-DD] onboarding | First setup of the brain`, with links to the changed files.
- Reply with a short summary: what is saved, what is still open, and the recommended first step.
