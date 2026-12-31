# Workflow: build a task

Use this when the job is to create a task from scratch that tests an AI model: a realistic work problem, the input files that go with it, and the facts a grader needs to judge the answer. The person's real work experience is the raw material.

Status: general process only, with no platform or project details. Lessons from your own jobs go into your project's lessons file.

Before anything: the gates in `core\YOU-STAY-IN-CHARGE.md` (AI use allowed on this project, own-words fields recorded). Then the platform's `PLATFORM.md` and the project's `RULES.md` in `work\(platform)\(project)\`.

---

## 1. Session start
1. Read the project's rules and lessons files, then the job's `NOTES.md` (its Decisions and Status)
2. List the job folder by date. A file newer than the last NOTES entry means work happened that NOTES doesn't describe: ask before building on it. (If the folder was attached rather than linked, file dates may be off; go by NOTES instead)
3. Tell the person where the job stands in two or three lines, then the next step

---

## 2. Roles on a build
| Who | Does |
|---|---|
| The person | Picks the idea and the field, writes the task text and anything else the project requires in their own words, answers design questions, checks every file, runs the platform's tests |
| Main agent | Brainstorms, writes the brief, builds the files itself (or writes numbered instructions when a worker agent builds), reads every built file and every test run, writes VERIFY rounds and the answer facts, keeps NOTES current |
| Worker agent (optional, rarely needed; usually only when the project requires a specific tool) | Builds the input files from one numbered instruction at a time, with access only to its own folder |
| Reviewer agent (optional) | A fresh subagent or chat, on a model as strong or stronger, that audits independently, only when the person says go |

If there is no worker agent, the main agent builds all the files in one go once the plan is settled, straight into the job's `inputs\` folder, and the VERIFY round checks them after. Every value still comes from the brief, and the content rules in `templates\worker-rules.md` still apply (everything fictional unless the brief marks it real, document properties scrubbed). Step-by-step numbered instructions are for an agent outside the main one, and that agent only gets access to what's meant for it.

---

## 3. Steps
1. **Start the job folder:** copy what this job needs from `templates\job\` (`core\JOB-DOCS.md` section 1) into the project's next numbered job folder. Log the start time in NOTES. Instruction updates are handled by the session-start check (`AGENT-INSTRUCTIONS.md` step 5)
2. **Idea first, files later:** start from the person's real experience. The agent asks first whether the person already has an idea. If they do, it builds on theirs: pressure-tests it and offers other angles only if asked. If they want options, it pitches freely: several scenario options from the person's background and from nearby fields they could still judge (where they'd spot a wrong answer and could build a perfect one), each with a line on why it might trip a model. Projects usually welcome experience applied to a related field, within reason. The person picks. Decide the single correct answer and the failure you're aiming at before any file exists. Run the failure-type check (`core\ACCURACY.md` section 3) and mark which options aim at a type not used lately, so the person can see what's fresh. Keep the runner-up ideas as a short ranked list in NOTES for step 10
3. **Task text:** where the project requires it in the person's own words, the person writes it in `SUBMIT-FIELDS.md` and the agent comments against the project's own checklist. Where drafting is allowed, the agent can offer a draft or options and the person writes the final version. Either way, check it against the project's checklist: every deliverable and format named, one clear answer asked for, nothing that hints at the trap
4. **Brief:** the agent writes the brief from `templates\brief.md`. With a worker agent, it creates the worker's folders the first time (`worker\`, `worker\_build\`, `worker\input-files\`), writes the brief to `worker\_build\BRIEF.md`, and copies `templates\worker-rules.md` into `worker\WORKER-RULES.md`. Without one, the brief goes in NOTES under Brief, and its answer and failure-design parts are the Answer facts and Trap list sections in NOTES, not written twice. The brief holds the full scenario, every name, date, number and rule, the answer and the failure design. It is the single source of truth. Questions for the person are asked in the chat and logged under Decisions in NOTES, never put in the brief
5. **Trap list and core answer facts:** before the first test, NOTES has one row per trap (what's planted, file and section, the right answer, the expected miss) and the core answer facts from `templates\answer-facts.md` (the correct solution, key figures with accepted ranges, must-have items), since the runs are graded against them. Both are updated every time a trap is added or strengthened
6. **Build:** without a worker agent, the main agent builds every file in one go from the brief. With one, it's one numbered instruction per file (`templates\worker-instruction.md`), run one at a time; after each, the main agent reads the built file itself, since a worker's "pass" is not proof
7. **Verify:** the agent writes a VERIFY round (`core\JOB-DOCS.md` section 3). The person checks and notes. Fixes are made the same way the build was: by the main agent directly, or through a new numbered instruction for a worker
8. **Package and test:** with a worker agent, copy the finished files from `worker\input-files\` to the job's `inputs\` folder and confirm it's an exact copy (the agent compares file hashes). Then strip personal info and document properties after the person's last save (`core\FILES-AND-CLEANUP.md` section 2), zip per the project's naming rule. Run the test the way the project says. Where the platform lets you save outputs, save every run in its own folder under `Runs\`, named so runs can be told apart (test number, model, run number). Where a run only lives on the page, the page is the record and NOTES names the run
9. **Read the runs:** grade each run against the answer facts. Log each failure in NOTES: which run, what it did, why it's wrong, where in the files
10. **Strengthen:** if the model passed, strengthen the current scenario, or, if the person wants a new one, take the next idea from the runner-up list in NOTES (step 2). Strengthen every weak spot at once, not just the one that cracked. New build pass (or instruction for a worker), new VERIFY round, new zip version; the old zip goes to `_superseded\`
11. **Audits:** after the first test the model passes, suggest a reviewer-agent audit and wait. After the first failing test, suggest a fairness audit: could a second answer also be defended? Does the trap answer fall inside an accepted range? Run either only when the person says go. Each is offered once; a no is logged under Decisions in NOTES
12. **Answer facts, finished:** complete the rest of `templates\answer-facts.md` in NOTES (how to get there, other valid methods, strong vs weak, how to grade). Where the project allows drafting, the agent drafts the final text in NOTES too; where it must be the person's own words, the person writes it
13. **Final checks:** the uploaded zip matches the tested one by file hash (if the agent can't see the person's computer, it gives the tested zip's name and size and the person uploads that exact download, `core\FILES-AND-CLEANUP.md` section 2); the task text is pasted word for word from SUBMIT-FIELDS; every field is final; final runs and any automated check results are saved
14. **Submit and close out:** the real time worked and the time reported on submit, both logged in NOTES and a row in `work\HOURS-LOG.md`, lessons written to the project's lessons file (and rules file if a step changed), loose files filed, job folder zipped (`core\FILES-AND-CLEANUP.md` section 3)

---

## 4. Rules for build instructions (worker agent only)
- Every value in an instruction comes from the brief. When the brief changes, search every instruction for the old value the same turn
- Fixes are new numbered instructions. Never edit an instruction that has already been run
- When asking a worker to run an instruction, name exactly one file: "Run only (file). Do not run any other instruction file." This includes the reply after a worker stops to ask a question
- Never put the trap, the answer or a hint in a file name, header, comment or highlight
- The worker's folder holds only the worker's inputs and outputs. Nothing the person reads or writes lives there

---

## 5. Building a reference deliverable (when the project asks for one)
Some projects also ask for the ideal finished answer. The person builds it; the agent writes the build steps and checks.
- **Spreadsheets:** per sheet, in order: one line on what it's for; the header row by column letter; names to create before formulas use them; then one table per data block with columns `Cell or column · What to type or formula · Should read`
- **Documents:** one table, one row per paragraph: `What to say · Source text (quoted word for word) · Link to the source`. Never a bare reference like "from file 01"
- When a grading line names a threshold or figure, the deliverable must say it in plain words
- Build it in the program the reader will use, and save it there before it ships
