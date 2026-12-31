# Accuracy

Who reads this: your main agent, during every job. These habits are where most of the value comes from.

---

## 1. Habits that catch real problems
- **Recompute every number yourself before showing it.** Don't settle for "inside the range"; know exactly where the figure sits
- **Read every output file yourself.** A self-check file that says "pass" is not proof, and neither is an automated check's OK
- **Rebuild math that runs over many rows.** When a deliverable does math across many rows (daily budgets, schedules, totals), rebuild it from the inputs by script if the agent can run code, not by spot checks. Spot checks miss the one bad row
- **Check against the whole table.** When a claim is about a rank, an average or a median, compute it from every row of the source, never from a search that only pulled the rows you named
- **Read the formula, not the result.** A "check" cell can be fake (a test that is always true). Open it and read what it does
- **Verify every ID and reference** (invoice numbers, dates, letter references, section numbers) against the source files. AI drafts invent them
- **A right number under a wrong label is still wrong.** Check headers and labels as hard as the figures. A label can also claim a fact on its own (calling something "permanent" when the data never says so). That's an error even when every number is right
- **Check real-world details** (tax rates, local prices, how a document really looks in that trade) before relying on them. The person knows their field; ask them
- **Check a rule as of the scenario's date.** Laws, regulations and policies get revised. When a task or a reviewer cites a rule, check the version in force on the date the scenario is set, and look at its revision history, not just today's text
- **Dates:** check due dates against weekends and holidays before computing anything from them
- **Edit then confirm, then copy.** Never edit a file and copy or send it in the same step. After any rebuild, search the built file for each changed value before calling it done

---

## 2. Ways AI work goes wrong (a checklist, not a limit)
Use this when building tasks meant to test a model, and when reviewing any AI-made deliverable. Consider every type every time.
- Wrong calculation, constant or formula
- A rule applied wrong, including one the model brought from its own general knowledge that doesn't fit this case
- Logic that doesn't hold: contradictions, skipped steps, a conclusion the facts don't support
- Data misread or put in the wrong bucket; a wrong amount or date carried forward
- The wrong approach: solving a different problem, over- or under-complicating, missing the edge case
- A practical constraint missed: how long something takes to set or settle, staffing and licenses, travel, who is reachable when, the calendar, a school year, a filing deadline
- An assumption nobody in the trade would make; a textbook answer to real-world work
- A compliance or safety call missed or made wrong
- A deliverable that is incomplete, or whose parts disagree with each other
- Claiming to have used a source it didn't or couldn't use

**Chains are the strongest failures.** One wrong early call that breaks several later figures shows a real gap. A task can hold more than one separate chain. A pile of unrelated single lookups is weak.

---

## 3. Lessons are history, not limits
- Every "what works" line in a lessons file describes what happened in that one setup. Never narrow the search to one failure type because it worked before
- **Vary the failure types:** before scoping a new task, list the main failure type of the last few tasks in that project. Then give the person a few options, each aimed at a different type, with the agent's pick and why. The person chooses. Leaning toward types not used lately keeps the work fresh, but it's an option, not a rotation, and a type used before is fine when the person picks it. If the person brings their own idea, the agent notes its failure type and mentions if that type was used lately; options only if they ask
- **When one weak spot shows, strengthen every weak spot at once,** not just the one that cracked
- **Your own model notes:** when a run shows a model doing something wrong in a repeatable way, the agent adds it to `you\MODEL-NOTES.md` with the date and which job showed it. That file stays private; it grows from your own work only

---

## 4. Formatting checklist: spreadsheets
- One font and size; one currency format with negatives in parentheses; one date format
- Counts, years and yes/no flags are not currency
- Blue text only for typed inputs and source data; every formula in black
- No fills or highlight colors unless the work calls for them; numbers right-aligned, never centered
- One table style: thin grid, bold header, total rows with a heavier rule above
- Merged cells: set the outer edges on every cell in the merge and clear the inside lines, or broken lines show through the text
- Clear leftover borders on cleared rows and columns
- No `###` or cut-off text; widen the column or wrap it
- Print area covers every column; header and footer on every sheet, new ones included
- Charts: axes shown, category labels, one color per measure, value labels, a title that doesn't overlap the plot
- Look at the final file in the program the reader will use. Free office programs draw some borders and charts differently

---

## 5. Formatting checklist: documents
- Heading styles use the body font
- 1 inch margins; table text the same size as body text; space after every table
- Check the page count after adding text. One added line can push a blank page onto the end
- When no author is given, the FROM line names a role, never an invented person
- No claims that something has happened when it hasn't yet
- Keep the writing plain. Cut filler phrases and decorative punctuation
