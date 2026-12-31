# Workflow: side-by-side model runs

Use this when the job is to give the same prompt to two (or more) models and get both to fail, get at least one to fail, or judge which one did better and why. The project defines which.

Status: written from general practice, not yet tested on a real job. Lessons from real jobs go into your project's lessons file.

If the project doesn't allow AI, the agent shares this checklist in the chat and steps back (Gate 1). Read it before you start and do the work yourself. Nothing from that project gets saved in the kit folder.

**Job files:** one job folder per prompt. NOTES holds the plan, the answer facts and the grades as a reference, `Runs\` each model's output where the platform lets you save it, VERIFY each failure claim, SUBMIT-FIELDS what you submit (`core\JOB-DOCS.md`). Many platforms give room on the page itself to track the runs; use it, and keep the files light.

Before anything: the gates in `core\YOU-STAY-IN-CHARGE.md`.

---

## 1. Before the first task
Record in the project's `RULES.md`: what the goal is (both fail, one fails, pick the better one), how many runs per model, what counts as a valid failure, and what gets submitted.

---

## 2. Design the prompt
- **Write your answer facts first,** before any model sees the prompt: the correct answer, the key figures, the trap and the expected miss. They go in NOTES, from `templates\answer-facts.md`
- **Aim at weak spots models share,** not one model's quirk: a chain of calculations where one early call breaks the rest, a rule that has to be applied in context, a practical constraint (time, staffing, the calendar, how long something takes), a long list of requirements
- Draw it from your field, or a nearby one you could still judge (where you'd spot a wrong answer). Real-world detail is what models get wrong. If you have an idea, the agent builds on yours; if you want options, it pitches some where AI help is allowed
- **Pick the failure type you're aiming for.** Where AI help is allowed, the agent runs the failure-type check (`core\ACCURACY.md` section 3): a few options aimed at different types, with its pick and why. You choose
- Nothing in the prompt should hint at the trap

---

## 3. Run and grade
1. Run each model the way the project says. Where outputs can be saved or downloaded, save each exactly as given, in its own folder under `Runs\`, named by test number, model and run number. Where they only live on the page (often with a way to rewind to a turn), the page is the record, and NOTES names the run and turn so you can find it again
2. **Grade each run on its own** against your answer facts, before comparing. Log each failure in NOTES: which run, what it did, why it's wrong, where
3. **Then compare.** If judging which is better, weigh correctness and severity over style and length (`rate-and-compare.md` section 2)
4. If you can, review the outputs without looking at which model is which, so expectations about a model don't color the grade

---

## 4. If only one fails, or neither
- Strengthen the task, not the trap for one model: make every weak spot harder at once (`core\ACCURACY.md` section 3)
- Don't tailor the prompt to one model's wording. A failure has to stand on the facts
- New version, new runs, old versions to `_superseded\`

---

## 5. After
- Write the failure explanation (or comparison) per model: what it did, where, why it's wrong, what right looks like. Where the project allows drafting, the agent drafts it in NOTES and you write the final version in SUBMIT-FIELDS. Where it must be your own words, you write it and the agent checks your facts and points out gaps
- Repeatable model behavior goes in `you\MODEL-NOTES.md`
- Lessons to the project's lessons file
- **Close out:** real time worked and the time reported on submit in NOTES, a row in `work\HOURS-LOG.md`, and the outcome line with the lessons (`core\HOW-THIS-WORKS.md` section 3)
