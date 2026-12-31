# Workflow: fix an AI-made draft

Use this when the job hands you an AI-written deliverable (a spreadsheet, a memo, a report), a fixed set of grading criteria, and the inputs, and asks you to correct and polish the draft until it passes every line and is work a professional would sign.

Status: general process only, with no platform or project details. Lessons from your own jobs go into your project's lessons file.

Before anything: the gates in `core\YOU-STAY-IN-CHARGE.md`. Then the project's rules file.

---

## 1. Steps
1. **Set up:** copy the job template. Put the original draft in `task-files\original\` before touching anything. It is never edited
2. **Audit:** recompute every key figure from the inputs, walk every grading line, check every citation and reference against its source, and open every file and look at it the way a reader would. Every finding becomes a VERIFY line
3. **Reviewer agent (when the person says go):** a fresh reviewer agent (`core\GLOSSARY.md`) audits blind, without seeing the first list until its own is written. Then the main agent goes through the reviewer's findings with the person, merges both lists into one fix list in EDITS, and updates VERIFY in the open round: new checks added, and existing checks corrected where the reviewer brought new information. The person approves the list before anything changes
4. **Edit the draft in place; don't rebuild it.** Keep its sheets, sections and layout. Additions (a new column, a source sheet) are fine. The job asks for a fix, and a full rebuild is a replacement
5. **Pick how the edits get made,** the person's choice: the person makes them from the EDITS steps, round by round, and the agent checks each one; or, if the agent can run code, it makes them by script from the original draft, so each round can be rebuilt cleanly from the start
6. **Review the edited files** against the grading lines and the fix list (a second opinion if the person wants one), then fix what turns up
7. **VERIFY rounds:** the person checks, with notes and screenshots under each file (how to grab one: `GETTING-STARTED.md` step 5). Repeat until the notes come back clean
8. **Final save in the reader's program:** open the spreadsheet and recalculate, then save; open the document and save. This stores real calculated values. After that last save, strip personal info and document properties (`core\FILES-AND-CLEANUP.md` section 2), then rebuild the zip from those copies and check it holds exactly the original file names
9. **Written fields** (notes to the grader and the like) are drafted in NOTES where the project allows; the person writes the final in SUBMIT-FIELDS, and writes any own-words field themselves
10. **Run the project's automated check if there is one, then submit.** The real time worked and the time reported on submit, both logged in NOTES for the person's own records, and a row in `work\HOURS-LOG.md`; lessons written; job folder zipped

---

## 2. Checks that catch real problems
- **After every round of changes,** the agent rechecks every value the changes touch, and anything built on them, before the next VERIFY round, without being asked
- Figures can change with the rounding method used. Recompute them yourself and know exactly where the draft sits, not just that it's "inside the range"
- Headers can be shifted while the numbers are right. A right number under the wrong header is still a fail
- Check formulas can be fake (a test that is always true). Read the formula
- Drafts invent references: ID numbers, letter dates, invoice numbers. Verify every one against the inputs
- When a requirement says what the work must not do, read its exact wording. Small words change what passes
- Check due dates for weekends and holidays before computing anything from them
- Then run the formatting checklists in `core\ACCURACY.md` sections 4 and 5

---

## 3. Tooling notes
- Some file tools report a save as successful when nothing changed on disk. After overwriting a file, confirm the content on disk
- Some agents can take control of the screen or apps. Ask once before doing it, and record the answer in `you\MY-RULES.md`. Either way, a final save the person does goes in VERIFY as a step for them
