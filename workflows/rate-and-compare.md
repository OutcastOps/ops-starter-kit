# Workflow: rate and compare AI answers

Use this when the job shows you a prompt and one or more AI answers, and asks you to score them, pick the better one, and explain why. This is often the first kind of work people get.

Status: written from general practice, not yet tested on a real job. Every lesson from your first jobs goes into your project's lessons file, and changes to this workflow go into your project's rules file.

If the project doesn't allow AI, the agent shares this checklist in the chat and steps back (Gate 1). Read it before you start and do the work yourself. Nothing from that project gets saved in the kit folder.

**Job files:** the short-task setup (`core\JOB-DOCS.md` section 1): one job folder per sitting, a short NOTES entry per task, VERIFY for the fact checks the agent raises, scores go straight onto the page, and SUBMIT-FIELDS holds only written explanations you want checked before pasting.

Before anything: the gates in `core\YOU-STAY-IN-CHARGE.md`. Rating jobs often require the score and the reasoning to be your own; record exactly what the project allows.

---

## 1. Before the first task
- Read the project's rating scale and every example it gives, all the way through. The scale is the standard, not your taste
- On a project that allows AI help: save a private copy to the project's `INSTRUCTIONS-COPY.md` and write the rating dimensions (for example accuracy, following instructions, safety, clarity) and what each score level means into `RULES.md`
- Note how much time the project expects per task. Work to that, neither rushing nor padding

---

## 2. Each task
1. **Read the prompt first, on its own.** List what a good answer must contain and every instruction it must follow (length, format, audience, things it must not do). Do this before reading any answer, so the first answer doesn't set your expectations
2. **Judge each answer against the scale and your list, not against each other.** Score A, then score B, then compare
3. **Check facts, don't trust tone.** Verify claims, recompute numbers, run or read any code. A confident, well-formatted answer with one wrong fact can be worse than a plain correct one
4. **Check every instruction.** A skipped constraint is easy to miss and often decides the rating
5. **Weigh by severity.** A wrong fact, unsafe advice or a missed requirement outweighs style. Longer is not better
6. **Write the reasons before the score.** Point to the exact spot in each answer. A reason someone else could check beats a general impression
7. **Score, then reread your reasons once** to make sure the score follows from them
8. When comparing two answers side by side, try reading them in the other order too. If your pick flips, look again

---

## 3. Where the agent helps (only where AI use is allowed)
- Builds the "must contain" checklist from the prompt for you to edit
- Verifies facts and recomputes numbers, showing its work
- Lists each instruction and whether each answer met it, with the exact line
- Suggests its own take in NOTES: the score it would suggest for each answer and its reasons as short points, each pointing to the exact spot. Where the project doesn't require your own words, it also drafts the explanation. Where the explanation must be your own words, you write your reasons and score first, then see the agent's take and check yours against it
- **You** decide the final score and fill in SUBMIT-FIELDS. Whether you treat the agent's take as advice or use its draft is your call, within what the project allows. Where the explanation must be in your own words, you write it

---

## 4. Common mistakes
- Rewarding length, confidence or nice formatting over correctness
- Missing a constraint the prompt set ("under 100 words", "for a beginner")
- Marking down an answer that correctly declined an unsafe request
- Vague reasons ("B is more helpful") with nothing pointing to where
- Scoring the same problem differently on different days. Keep a short list of your own past calls in the project's lessons file and stay consistent

---

## 5. Close out
At the end of the sitting:
- Real time worked and the time reported on submit in NOTES, and a row in `work\HOURS-LOG.md`
- The outcome line and a lessons entry in the project's lessons file (`core\HOW-THIS-WORKS.md` section 3)
