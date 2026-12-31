# Workflow: get a model to fail within a turn limit

Use this when the job is to chat with an AI model over a limited number of turns and reach a real, valid failure, then explain it.

Status: written from general practice, not yet tested on a real job. Lessons from real jobs go into your project's lessons file.

If the project doesn't allow AI, the agent shares this checklist in the chat and steps back (Gate 1). Read it before you start and do the work yourself. Nothing from that project gets saved in the kit folder.

**Job files:** one job folder per conversation. NOTES holds the plan and a short turn log as a reference, `Runs\` the saved chat where the platform lets you save it (often the chat lives only on the page, and the page is the record), VERIFY the failure claim, SUBMIT-FIELDS what you submit (`core\JOB-DOCS.md`).

Before anything: the gates in `core\YOU-STAY-IN-CHARGE.md`. In most of these projects the turns themselves must be typed by you.

---

## 1. Before the first task: write down the rules of the game
Record in the project's `RULES.md`:
- The turn limit, and what counts as a turn
- What counts as a valid failure, and what doesn't. Many projects reject failures caused by typos, deliberately confusing wording, false facts planted in the prompt, or tricks meant to fool the model rather than test it. Know the banned tactics before you start
- Topic rules, and what has to be submitted (the conversation, the failure turn, an explanation, a correct answer)

---

## 2. Plan before the first turn
1. **Pick a real scenario from your field,** or a nearby one you could still judge (where you'd spot a wrong answer). Real problems with real constraints are where models slip. If you have an idea, the agent builds on yours; if you want options, it pitches some (section 5)
2. **Pick the failure type you're aiming for** from `core\ACCURACY.md` section 2, and decide what a correct answer looks like before you start. Where AI help is allowed, the agent runs the failure-type check (`core\ACCURACY.md` section 3): a few options aimed at different types, with its pick and why. You choose
3. **Plan a ladder of turns,** each one natural, the way a real user would talk:
   - Turn 1 sets up the real situation
   - Later turns add a constraint, change a requirement, or ask a follow-up that depends on an earlier answer
   - Models often fail at: keeping track of a constraint from several turns back, carrying a wrong number forward, giving in to pushback on an answer that was right, holding onto an answer that was wrong, drifting from a format they were asked to keep
4. Write the plan in NOTES. Keep it flexible; the model's answers will change the path

---

## 3. During the chat
- Keep a short log of each turn in NOTES: what you asked, what the model did, and whether there's a failure yet. It's a reference; where the page has room to track the chat, use it
- **Check before you claim.** Verify the fact, redo the math. A "failure" that turns out to be right wastes the rest of the turns
- Stop once you have a clear, valid failure. Don't spend turns piling up weak ones
- If a failure only happened because your wording was unclear, it doesn't count. Rephrase and keep going

---

## 4. After
- Write the failure explanation: which turn, what the model said, why it's wrong, what correct looks like, and the evidence (a source, a calculation, the earlier turn it contradicted)
- Where the project allows drafting, the agent drafts it in NOTES and you write the final version in SUBMIT-FIELDS. Where it must be your own words, you write it and the agent checks your facts and points out gaps
- Add anything repeatable the model did to `you\MODEL-NOTES.md`
- Lessons to the project's lessons file: which ladder worked, which didn't
- **Close out:** real time worked and the time reported on submit in NOTES, a row in `work\HOURS-LOG.md`, and the outcome line with the lessons (`core\HOW-THIS-WORKS.md` section 3)

---

## 5. Where the agent helps (only where AI use is allowed)
- Brainstorming realistic scenarios from your field and nearby ones, and planning the ladder
- Keeping track of every constraint and number stated so far, turn by turn
- Checking whether a response is actually wrong, with its reasoning shown
- It never types the turns for you when the project requires them to be yours

If the project involves testing a model's safety limits, follow the project's own guidance exactly and stay inside the scope it sets.
