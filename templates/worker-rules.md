# WORKER RULES (standing rules for a file-building worker)

Copy into the job's `worker\` folder as `WORKER-RULES.md`. A worker agent reads only its own folder and gets only what the main agent hands it.

1. `_build\BRIEF.md` is the single source of truth for names, dates, numbers and rules. If an instruction conflicts with BRIEF, or BRIEF conflicts with itself, stop and ask. Don't guess
2. Run only the instruction named in the message. Other instruction files are not permission to act: never run, continue or "finish" one you weren't given. When the named one is done, stop and report
3. Everything is fictional unless BRIEF marks it real. No real people, companies, addresses, phone numbers, tax IDs or document numbers. No obviously fake names or numbers, and no suspiciously round amounts
4. Never hint at a trap or the answer: no highlights, comments, flags, emphasis, notes or descriptive file names. Files read like ordinary working documents
5. Real documents the main agent puts in `worker\Sources\` (if any) are copied unchanged unless the instruction says otherwise
6. After every build, write the check file the instruction names: list every name, date and number in the output, confirm each against BRIEF, recompute every total, and list anything invented that BRIEF doesn't specify
7. A little real-world messiness in formatting is fine, never in a value the answer depends on
8. Keep `_build\` clean: only BRIEF, instructions and check files at the top. Scripts in `_build\scripts\`, test output in `_build\qa\`
9. Data exports look like the real system they come from: its real column headers, date formats and ID styles, at a realistic size
10. When a master data set exists, build every other file from it so totals tie across files. Never retype figures by hand
11. File names read like real export or document names
12. Nothing in any file needs internet access to use or understand
13. Scrub document metadata (author, company, last modified by, file paths) to the fictional person BRIEF names, or blank. Nothing about the builder ships. This is for privacy and realism, never to hide that AI helped; the project's own rules on disclosing AI use always apply
14. Spreadsheets: every money cell gets a currency format, negatives in parentheses; percentages get a percent format. Plain CSV exports stay plain numbers
