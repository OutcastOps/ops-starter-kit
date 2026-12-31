# Workflow: revise a document or deck

Use this when the job is to judge an AI-made document or slide deck and improve it: find what's wrong, decide what to fix, and make the fixes. Projects differ in what they ask you to grade and report. Those specifics go in the project's rules file.

Status: general process only, with no platform or project details. Lessons from your own jobs go into your project's lessons file.

Before anything: the gates in `core\YOU-STAY-IN-CHARGE.md`. Then the project's rules file. The project's own field names, dropdown values and step order go in that rules file, not here.

---

## 1. How the work is split
- The agent goes through everything, checks every number against the source files, and gives findings with its reasoning
- The person checks each finding, makes the call, and makes the edits. If the person prefers, and the agent can run code, the agent makes them by script instead and the person checks them
- Every finding becomes a VERIFY line with a link to the file and the page or slide to look at

---

## 2. Setup: save everything the job gives you first
Before the first pass, save all of it into `task-files\original\`: the instructions, the grading criteria, the files, and anything the job page shows but doesn't let you download (saved as given in its own `.md` file: pasted text or a screenshot). Some parts of a job page are easy to miss, so look for collapsed sections.

Reason: a requirement that turns up after the first pass means redoing the pass.

---

## 3. Steps
1. **First full pass:** every slide or page, every number, every claim. Findings into VERIFY
2. **Reviewer agent (optional, only when the person says go; fine to skip):** an independent audit of the whole job, written without seeing the first pass's findings, then compared with every VERIFY line for missed issues, verdicts and ratings. Run it before any field is filled in
3. **Fields, once the findings are settled:** the agent drafts the written fields in NOTES where the project allows, each with the VERIFY lines behind it. The person fills in every field in `SUBMIT-FIELDS.md` (dropdown values word for word from the project's rules file) and writes anything the project requires in their own words
4. **Edit steps:** the agent writes them into `EDITS.md` in page order, with the exact text to find and the exact text to put in its place
5. **The edits get made** (by the person, or by script if that's their choice), then the agent checks the saved file against every edit step and rechecks every value the edits touch
6. **Before upload:** check the saved file (every edit present, formatting matches the original) and an exported PDF (page count right, every page shows correctly). Close the program before uploading, then strip personal info and document properties (`core\FILES-AND-CLEANUP.md` section 2). If the project has an automatic check, run it once every field is final
7. **Submit and close out:** the real time worked and the time reported on submit, both logged in NOTES and a row in `work\HOURS-LOG.md`; lessons written; job folder zipped

---

## 4. Standing rules
- **Check against the whole table.** A claim about a rank or a median gets computed from every row of the source, never from a search that pulled a few named rows
- **Pasting into the deck:** paste as text only (or type it) so the text takes the box's existing font, size and color. The agent checks each edited text run's formatting against the original
- **Text inside chart images** can only be fixed by rebuilding the image: same data, same pixel size, same colors. Save it to `task-files\edited\`; the person swaps it in with the program's "change picture" option so position and size stay put
- **Know what's being graded.** Depending on the project, that might be the original draft, changes someone else made, or your own fixes. Write down which, in the project's rules file, before starting
