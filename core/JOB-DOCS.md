# Job docs: the four-file standard

Who reads this: your main agent, when it sets up or works in any job folder. Copy the job template from `templates\job\` to start.

---

## 1. The four files
Every job, in every project, gets the same four working files. A project only changes this for a real reason, written as a dated change in that project's rules file.

| File | Holds | Who works in it |
|---|---|---|
| `NOTES.md` | The agent's running file and the one home for facts: findings, numbers, answer facts, source lists, decisions made, time log | Agent writes. Person reads |
| `VERIFY.md` | Fact claims for the person to check with their own eyes, one line each. A decision that rests on a check goes on a **Call** line right under that check | Agent writes. Person marks and calls |
| `EDITS.md` | Every change step (Where / Now / Change / Why / After) with a Done box. The Done boxes are the change log | Agent writes. Whoever makes the change checks the Done box; a change the agent made also gets a VERIFY line so the person confirms it. For a field that must be the person's own words, the agent leaves the Change line to the person and says what the new text must achieve |
| `SUBMIT-FIELDS.md` | Every field the platform asks you to fill in, ending as its final text. At job start the agent copies in the current text of every field so this file is the live copy of the page. Written fields are drafted in NOTES where the project allows | Agent copies in the page. Person fills in every field (yes/no, dropdowns and checkboxes too) and writes the final wording here. On short tasks, only written fields (see Short tasks below) |

- **No fifth working file** unless it holds something none of the four can (a long build checklist for a large spreadsheet counts)
- **No empty sections.** The templates show every section a job might need. At setup, copy only the sections and folders this job needs, and add one back if it's needed later. Don't copy the `_keep.md` placeholder files; they only keep empty folders in the kit. The Notes blocks are the exception: they are the person's spots to write in
- **Files only a worker agent reads** (its instructions and self-checks) live in the worker's own folder, never at the top of the job folder
- **Folders in the template:** `task-files\original\` (exactly what you were given, never edited), `task-files\edited\` (your edited copies of given files), `Runs\` (model test outputs, one folder per run), `Attachments\` (screenshots), `_superseded\`. Delete the ones a job won't use
- **Folders made only when needed:** `worker\` (a worker agent's own folder, on build jobs), `inputs\` (the finished files a build job ships), `VERIFY-AIDS\` (check helpers, never shipped)
- **Short tasks** (rating, comparing, short prompts): most of this work happens on the platform's page, and the agent is on standby for questions and checks, so the files stay light. One job folder per sitting or batch, not per task, and for these a job means one sitting. Copy only NOTES, VERIFY and SUBMIT-FIELDS. NOTES holds a short entry per task. VERIFY can be a plain list of the claims worth checking, without the full format in section 3. Scores, dropdowns and checkboxes go straight onto the page; SUBMIT-FIELDS holds only written answers the person wants checked before pasting. Close-out is the time log, a row in `work\HOURS-LOG.md`, the outcome line and lessons; no zip unless the project or the person wants records kept

---

## 2. Where decisions go
- **A decision that rests on a fact** goes on a Call line directly under that fact's check in VERIFY, naming the EDITS step it unlocks, never gathered at the end of a section. A decision that rests on a group of checks goes right after the group's last line and names the checks (examples in `templates\job\VERIFY.md`). One place to look and decide
- **A decision with no fact behind it** (a design choice, which of two layouts) is asked in the chat: the question, the options and the agent's recommendation. The agent logs the answer as one line under Decisions in NOTES the same turn, so it isn't lost
- No file holds open questions. Anything still undecided is listed under Status in NOTES until it's asked

---

## 3. VERIFY sheets: the format
- **What it is:** an eyes-only check sheet. One line per claim, written so the person can look and mark. Anything the person has to do or change goes in EDITS, never in VERIFY
- **Title:** `# (job) VERIFY, round N (what changed)`. A new round goes in **below** the last one, under its own title. A round covers only what changed since the last round
- **One section per file.** The section heading is the file's name as a link that opens it. Only one file needs to be open at a time
- **Check lines:** `- [ ] **ID** Where: (sheet and cell, page, section, row). (the claim, with the actual values written out)`. Values are in the line itself, so the person never needs more than two windows open. Number the lines A1, A2 and so on in round 1, B1, B2 in round 2, so every ID points to one line. A check that crosses into another file links that file inline
- **Scroll order:** the lines in a section run in the order the person meets them scrolling that file top to bottom (page, then spot on the page; row order for sheets and tables; criterion number for a rubric). A claim about the whole file goes first. Sort a round's lines by Where before giving out IDs, and put a line added later at its Where spot, not next to the ID it relates to. Before saving, read each section's Where values and confirm they only go forward. EDITS steps for a file follow the same order
- **Changed files:** every file the person has to re-save gets its own line in its section: `- [ ] Final step: opened in (program), saved and closed`. Saving stamps the person's name into the file's properties, so the agent strips them after the last save, before upload (`core\FILES-AND-CLEANUP.md` section 2). That's an agent step, not a check line
- **Check aids:** when a claim only shows by joining files, the agent builds a helper (a small sheet with live formulas) in a `VERIFY-AIDS\` folder. It gets its own section, marked "not a task file", and never ships
- **Section order:** source files first, then the outputs being judged, then anything graded against them. Inside that order, files that open in the same program sit together (all the PDFs back to back), so the person can keep one viewer window in place. A project can set its exact order in its own rules file
- **A Notes block under every section.** The agent never pre-marks a line
- **Before calling a round done,** the agent reads every Notes block and every screenshot linked from one. Missed notes are the most common way a round goes wrong
- **Links in EDITS and SUBMIT-FIELDS too:** any file named in a heading or step is a link that opens it, never a bare path
- After writing, the agent confirms every link opens a file that exists

---

## 4. Round-based docs
- Any doc built in rounds (VERIFY, EDITS, question rounds) puts the **newest round at the bottom**, so the file reads in order from top to bottom. Running logs (the time log in NOTES) work the same way
- **A new round opens only after the person has worked the current one** (marked lines, made Calls, checked Done boxes, left notes, or said it's done). Until then, new findings and steps fold into the open round: each line goes into its file's section at its scroll spot, IDs keep counting, duplicates merge, and the round title widens to say what it now covers. The agent says in one line of chat what it folded in. Open a new round early only when folding in makes no sense (a rerun replaced results the person already worked), and say why
- **A few unchecked lines don't hold a round open.** Once the person has gone through a round, it counts as worked even if some lines are still unchecked (missed or skipped). The next finding opens a new round as normal, and the agent lists the unchecked lines from the last round in chat so nothing gets lost

---

## 5. Optional: if you use Obsidian
- Links to other `.md` files work best as paths relative to the file (`[NOTES.md](NOTES.md)`), so they open inside Obsidian
- Never write angle-bracket placeholders like `<name>` in a note. Obsidian reads them as code and stops formatting the rest of the file. Write `(name)` instead
- Dollar signs can be read as math. Write `\$` in notes, but plain `$` in any text the person pastes or types elsewhere: SUBMIT-FIELDS, field drafts, and the Now and Change text in EDITS (a backslash breaks a Find in Word)
- Obsidian opens a file at the top each time you switch to it. If the person uses Obsidian, the agent offers once, when the first real VERIFY round goes out, to put the newest round at the top of VERIFY and EDITS instead, so it's the first thing they see, and records the answer in `you\MY-RULES.md`
- Paste-ready field text that Obsidian would format (tables, headers, lists) goes inside a code block that opens with three backticks and the word text, so it shows raw with a copy button
