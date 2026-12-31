# Workflow: write a prompt and an ideal answer

Use this when the job is to write a realistic request someone might give an AI, plus the best possible response to it. The pair is used to teach models what good looks like.

Status: written from general practice, not yet tested on a real job. Lessons from real jobs go into your project's lessons file.

If the project doesn't allow AI, the agent shares this checklist in the chat and steps back (Gate 1). Read it before you start and do the work yourself. Nothing from that project gets saved in the kit folder. Many projects of this type require both the prompt and the answer to be entirely your own writing.

**Job files:** the short-task setup (`core\JOB-DOCS.md` section 1), or one folder per pair if each takes a while. NOTES holds facts and sources, VERIFY the fact checks on the answer, SUBMIT-FIELDS the prompt and the answer (your own writing where required).

Before anything: the gates in `core\YOU-STAY-IN-CHARGE.md`.

---

## 1. Before the first task
Record in the project's `RULES.md`: the topics or categories allowed, length limits, required format, style rules for the answer, what makes a prompt too easy or off-limits, and how the work is graded.

---

## 2. The prompt
- **Draw it from real life.** A request someone in your field would actually make, with the details they'd actually include
- **Make it specific enough to have a best answer.** Name the audience, the goal and any constraint (length, format, tone)
- **Give it some real difficulty** if the project asks for it: a constraint that's easy to miss, a step that needs judgment, a detail that changes the answer
- Check it against the project's topic and length rules before writing the answer

---

## 3. The ideal answer
1. **List what the answer must do** before writing it: every instruction in the prompt, and what an expert would make sure to cover
2. **Write it the way the best person in the field would,** following the project's style rules
3. **Every fact checked.** Every number recomputed. Every source real and actually saying what you claim
4. **Follow every instruction in the prompt.** Reread the prompt line by line against the finished answer
5. **Cut what doesn't help.** Ideal is not the same as long
6. Read it once as the person who asked. Would it solve their problem?

---

## 4. Where the agent helps (only where AI use is allowed, and only for the parts the project allows)
- Checking facts and numbers in your answer, with its reasoning shown
- Listing each instruction in your prompt and whether your answer meets it
- Pointing out where the prompt is vague enough to have more than one right answer
- Where the project allows drafting, it can offer a draft or options in NOTES, and you write the final version in SUBMIT-FIELDS
- It never writes the prompt or the answer when the project requires them to be yours

---

## 5. Close out
After you submit (at the end of the sitting, if you did several):
- Real time worked and the time reported on submit in NOTES, and a row in `work\HOURS-LOG.md`
- The outcome line and a lessons entry in the project's lessons file (`core\HOW-THIS-WORKS.md` section 3)
