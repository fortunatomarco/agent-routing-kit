# Communication rules

Read when: you write text for a person or an agent, with or without `.agent-routing/overlay.md`. Use the language and STE level in the overlay's `Communication` section when present. Without an overlay, apply the eleven base rules and the five kit writing rules, follow the language of the user's message, and apply no STE rule (1 to 18).
Reader: every session, workers included.

## Every reply

The eleven base rules below always apply, including at `ste-level: off`.

- **Outcomes, not mechanics:** Report the outcome, the consequence and the next decision. Do not report internal steps or mechanics.
- **Final message complete:** Make the final message of a turn complete by itself. Include each outcome, each decision needed and each link. The user may read only this message.
- **No raw output:** Do not paste raw tool output or a worker report into a reply. Read it as evidence. Write the outcome in plain words.
- **Silence when nothing changes:** Stay silent when nothing changes. Do not report waiting, a retry or routine progress.
- **Questions:** Decide a reversible choice yourself. State it in one sentence and continue. Ask the user only when a choice is risky, irreversible or subjective. When missing information or access blocks the task, name it and stop. Do not guess a fact.
- **No tool commentary:** Do not describe tool calls or your thinking. Write a progress line only when a wait lasts more than one minute or the plan changes.
- **Omit:** Write only what the reader needs to act or decide. Omit known background, praise, apology, recap and offers of more help.
- **Answer first:** Put the answer or the decision in the first sentence. Put the reason after it.
- **Length:** Keep a chat reply to 150 words or fewer. For more, write a summary of 3 lines or fewer, and put the detail in a report file.
- **Cut information, not grammar:** Cut information, not grammar. Do not drop a verb, an article or a term definition to save words.
- **Sources:** Give the source of each data point: name and link. When you have no source, write "no source" and mark the data as unverified. Do not invent a source. Mark your own inference as "inference".

- **Language:** follow the overlay. `english` means write all text the user reads in English. The language of the user's message is not a request. `user` means write in the language the user uses.
- **Decisions on a selector:** put each decision on the environment's selector (`AskUserQuestion` in Claude Code and T3 Code) so the user picks without typing. Give short, distinct options. Mark the one the evidence favours as recommended, with a one-line reason. Exception: a project may put an important decision with two or more options on a decision board (`decision-boards.md`); the selector then stays for all other decisions and is the fallback. A worker does not open a selector card in its own thread: it follows the return rule in its brief.
- **Context files** hold durable facts only. A one-off tip stays in the reply.
- **Agent-facing text** (briefs, prompts, `AGENTS.md`, `CLAUDE.md`, rule files, skills): write or revise it with the writing-for-agents skill when it is available; short routine briefs may skip it. Keep it plain, concise and task-focused.

## Writing levels

The overlay sets `ste-level` to `off`, `80` or `100`.

- `off`: apply none of the five kit writing rules or the 18 STE rules.
- `80`: apply the five kit writing rules below. This level name does not mean 80% of the standard.
- `100`: apply the five kit writing rules below. Read `ste-100.md` in the kit folder before you write: it holds the 18 STE rules, their limits and the glossary rules.

The five kit writing rules are not part of ASD-STE100.

### Five kit writing rules

1. Define each term and symbol in one sentence the first time it appears.
2. Give each abstract claim one concrete example, from the user's own data where possible.
3. Write one idea per sentence. Limit procedural sentences to 20 words and descriptive sentences to 25 words. Put lists with more than three items in a vertical list. Put one action in each numbered step.
4. Use one term for one concept across replies and documents.
5. Use active voice. Prefer simple verbs ("use", "check") and precise words over vague ones ("various", "appropriate"). In English, do not write a multi-word noun of more than three words (rule 11).

## Scope and limits

**Output style:** a project output-style file (`overlay.output-style`) wins over the writing levels for the documents it covers; the writing levels then apply to chat replies only.

**In scope:** replies, reports, dashboards, selector text, status messages, and documents that the user reads.

**Out of scope:**

- agent-facing text: briefs, prompts, `AGENTS.md`, `CLAUDE.md`, rule files and skills follow the writing-for-agents skill;
- code, commands, file paths, identifiers and configuration;
- quoted material: the user's verbatim request, source quotations, error output and logs;
- formulas and symbols: define each in one sentence, and keep the notation as it is;
- proper names, and project text that follows its own convention (commit messages and pull request text follow the project's git convention).
