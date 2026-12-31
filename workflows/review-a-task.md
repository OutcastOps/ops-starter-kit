# Workflow: review someone else's task

Use this when the job is to check and improve a task someone else built: usually their prompt, the files that go with it, how they say a model failed, and how the answer gets graded. The project's rules file holds what this particular project includes.

Status: general process only, with no platform or project details. Lessons from your own jobs go into your project's lessons file.

Before anything: the gates in `core\YOU-STAY-IN-CHARGE.md`. Then the project's rules file. Edits you make to someone else's task are your own work, and you are responsible for every one.

---

## 1. Fit screen before taking the job
First, check the job against the project's hard limits: number of files, length and file types. If it's over one, tell the person before reading further.

Then pull only what decides whether to take it:
1. The task text and the claimed failure. Enough to judge whether the field is one you know, and whether the failure looks solid or rests on a judgment call
2. The input files, only if the fit looks right, so the agent can spot-check the core failure against the source. While they're open, look for copied published material: copyright lines, publisher names, or passages that read like a published source. Tell the person before they decide, with what replacing it would take

Only take work inside what you know. If you couldn't build a perfect answer to it yourself, skip it.

---

## 2. Pull all the context first
Before any finding or edit, save everything the job gives you into `task-files\original\`, exactly as given:
- Every written part of the task (prompt, answer description, grading criteria and so on), each saved as given in its own `.md` file (pasted text, or a screenshot if that's how the person shares it)
- Every file, downloaded as given
- Any automated check results and any earlier reviewer's notes, with their dates, so the timeline is clear

Read all of it before judging anything.

**Second opinion early:** once the first VERIFY and EDITS round is written, suggest a reviewer-agent scan of the whole job before the person works that round, not after, and run it only on their go. Its findings fold into round 1 (new checks added, existing ones corrected where it brought new information), so the person works one combined round. Catching problems before the first round saves rework later.

---

## 3. Findings
- Every finding the agent raises becomes a VERIFY line naming the exact place to look. Nothing is true until the person has looked
- **Note where each finding came from** (the agent, the reviewer agent, an automated check, or the person who built the task), so the person knows how much weight to give it
- **VERIFY order:** the format in `core\JOB-DOCS.md` section 3: source files first, then whatever is built on them, then the grading, with lines in each file's scroll order. Say which finding matters most in the chat when the round goes out
- Automated checks and helper agents are second opinions, same as your own agent. The person is the professional

---

## 4. Fix order and edits
- **Fix order depends on the problem.** If the source files or the prompt clearly need changing, that comes first: make the change, and the agent points the person to rerun whatever it affects (tests, graders, checks) where that applies. If the task no longer fails, that's the outcome. Hours of edits on a task that may not be valid are wasted. When a problem can be fixed somewhere else while the source files stay truthful, take that smaller fix, the one with the least knock-on effect
- **Edit entries in EDITS.md** follow `core\JOB-DOCS.md`. If the project wants changes listed in its own order or with its own labels, use those and note them in the rules file. The decision on each change sits under the matching VERIFY check. For a field that must be the person's own words, the step gives Where, Now, Why and what the new text must achieve, and the person writes the Change
- **Use current numbers.** After any delete or add, the agent works out the new numbering and gives every reference as it stands now, with the item's text alongside. If it can't confirm the current number with confidence (a pasted list and the live page don't always share an order), it uses the item's text and where it sits instead
- **Related checks move together.** When you change one, look at every other check that tests the same thing
- Edited copies go in `task-files\edited\`; strip personal info and document properties after the person's last save (`core\FILES-AND-CLEANUP.md` section 2)

---

## 5. Grading criteria (when the task has a rubric or checklist)
- **Learn the grading scale, then look for double negatives.** Projects grade in different ways, so find out how this one's scale works and note it in the project's `RULES.md`. A criterion worded as a negative can end up grading backwards, depending on that scale. Find those before any other rubric edit (a clearly needed source or prompt change from section 4 still comes first) and reword each as a plain positive statement where the project allows it
- **Worked examples:** when a criterion gives an example, say what alone does not pass, so a partial answer can't slip through on the example
- **Don't pin one method when the source allows several.** If the source files accept more than one way to do something, the criterion accepts them all
- **The answer key's own plan isn't a source requirement.** A date or step the answer key chose for itself can't become a must-have unless the source files require it
- **Before the person works the edits,** check the failing run against every new or reworded criterion and write the expected grade into that EDITS step's After line, so a change that would flip the failure shows up early

---

## 6. Run order and closeout
1. Make the agreed changes in the order section 4 sets: a clearly needed source or prompt change first, otherwise the smaller fix first
2. If files changed, re-package and re-upload them
3. Then run any automated checks. They read what was uploaded, so never run them on something you're about to change
4. Written fields (reviewer notes and the like) are drafted in NOTES where the project allows; the person writes the final in SUBMIT-FIELDS, and writes any own-words field themselves
5. The real time worked and the time reported on submit, both logged in NOTES for the person's own records, and a row in `work\HOURS-LOG.md`; lessons written; job folder zipped (`core\FILES-AND-CLEANUP.md`)
