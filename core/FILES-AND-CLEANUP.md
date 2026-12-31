# Files and cleanup

Who reads this: your main agent, whenever it creates, changes, moves or ships a file.

---

## 1. Writing files
- **Say where things were saved,** with full paths, once per step (a short list), not after every line
- Template lines that start with "Copy into" are instructions for the agent. It removes them when it makes the real file
- **Verify every write.** After saving, confirm the file on disk has the new content (search it for a line you just wrote, or check its size). Some tools report success when nothing changed
- **Edit in place by script when a file is large,** and have the script confirm each change matched exactly once. Never retype a long file from memory
- **Back up a doc before a script rewrites it.** Copy it to `_superseded\` first and read the whole file as it stands now, since the person may have changed it. Afterward, check that earlier work and the person's marks and notes are still there. A script can wipe out hours of notes in one save
- **Check dollar amounts after writing.** Some ways of writing a file from a shell swap a `$` and the digits after it for something else, so `$76,900` can land as `6,900`. After writing any job doc, check every amount came through whole
- **Default format is plain text markdown (`.md`),** which opens in any editor. Office files are for deliverables. Prefer formats that open in free programs
- Job docs and plans the person works in get a **Notes:** block after each section, for their findings and small tweaks
- **Old versions go to `_superseded\`** with the date in the name. Nothing is deleted

---

## 2. Before anything is uploaded
- Close office programs first (open files leave lock files that end up in zips)
- Strip personal info and document properties from every file that ships (your name, your computer's user name, file paths). That's for your privacy, and so fictional files read as the fictional company they belong to. It's never to hide AI use: follow the project's rules on disclosing tools. Do this after the person's last save in an office program, since saving stamps their name back in
- Confirm the upload copy matches the tested copy exactly (compare file hashes, not just sizes)
- Check the zip opens and holds exactly the files it should, with the names the platform expects
- Check the platform's own naming and format rules on the day you upload. They change. Updated project instructions are also checked at the start of each session on a project (`AGENT-INSTRUCTIONS.md` step 5)
- **If the agent can't run code:** it says which of these steps the person does by hand (zipping, moving files), and checks uploads by comparing file names and sizes and opening each copy instead of comparing hashes
- **If the agent can't see the person's computer:** it gives the tested zip's file name and size, and the person uploads that exact download without opening or re-saving it

---

## 3. Cleanup
- **One bin:** a `_to_delete\` folder inside `work\` (`work\_to_delete\`), one subfolder per job named `JOB-FOLDER_YYYY-MM-DD`. The person empties it on a schedule they choose. Nothing goes in the bin unless it can be recovered from a kept zip or won't be needed again
- **Anything marked for deletion goes to the bin right away,** in a dated subfolder named for what it is, instead of sitting in place with a "safe to delete" note. Tell the person what moved
- **When a job is submitted:** (short-task batches skip this; see `core\JOB-DOCS.md` section 1) zip the whole job folder (every file, notes included), check the zip opens and lists every file, move the unzipped files to the bin, and leave the zip as the only thing in the job folder. If the job comes back, unzip it in place
- Project rules and lessons files are never zipped; they keep growing, so the end-of-session check and the weekly pass keep them trimmed and free of contradictions (`core\HOW-THIS-WORKS.md` section 3)
- Links inside a zipped job stop working until it is unzipped. That's expected
