# Getting started with Ops Starter Kit

Start here if you're the person. (`AGENT-INSTRUCTIONS.md` is for your AI agent, and `README.md` is the overview.) This connects you, your AI agent and the kit folder. Once that's done, your agent takes it from there.

The kit is free and comes as is, with no warranty. AI makes mistakes, so keep backups and check everything yourself. The full notice is in `LICENSE.md`.

**What you need:** a computer, and an AI app that can read and write files in a folder on it. Most major AI apps can now, in their desktop versions. Some kinds of work also need the app to run small programs; the desktop apps and command-line tools in step 2 can. Words that are new to you are in `core\GLOSSARY.md`. The kit writes folder paths with `\` (the Windows way); on a Mac the same path uses `/`. Same folders.

---

## 1. Move the kit folder to where it will live
Put the kit folder wherever you keep your work. Everything your agent writes will go inside it, so pick a place you'll find again. Keep it on your computer itself. A synced folder like iCloud Drive or OneDrive is fine, but a folder that only lives in Google Drive or another web drive can't be reached by your AI app. (If you write in Google Docs, that's fine for your own documents; your agent works in the kit's text files.)

**Opening the kit's files:** they're plain text `.md` files, so any text editor opens them. On Windows, right-click a file, choose "Open with" and pick Notepad. On a Mac, right-click, choose "Open With" and pick TextEdit. Tables show as plain text with `|` marks, which is still readable. Obsidian (step 3) makes them easier to read and lets you check boxes with a click.

**If you don't have the kit yet,** download the zip from the newest version at https://github.com/OutcastOps/ops-starter-kit/releases.

**If the kit came as a zip file,** unzip it first (on Windows, right-click it and choose Extract All). Avoid keeping it in a school or work account's OneDrive: if that account closes, the kit and everything in it go with it.

---

## 2. Link the kit folder to your AI app
This is the most important step. Your agent needs to read and write files in the kit folder, and your work chats need to stay connected to it. The project or folder you set up here is your **kit project**.

**The kit is built for an AI app that can link a folder,** which usually means the app's entry-level paid plan. That's the easy way, and the way the kit is designed to be used. The kit itself is free. Which plan you need varies by app and changes over time, so if the steps below don't match what you see, search the web for your app's name plus "connect a folder to a project" and follow the app's own help page.

How it works in the main apps at the time of writing (December 2026). Apps change often, so if a button has moved, the app's own help pages will show where it went:

| App | How to link the kit folder |
|---|---|
| Claude (desktop app) | Click Projects, then New project, and link the kit folder to it (needs a paid plan) |
| ChatGPT (desktop app) | Install the ChatGPT desktop app and sign in. Under "Choose where to work", open a folder (or create a project) and pick the kit folder. For work with files, use Work mode, switched with the toggle above the message box |
| Gemini (desktop app) | In the Gemini app, click Task below the message box, then under Connected folders add the kit folder (you may need to give permission first) |
| Grok (desktop app) | In the Grok desktop app, open Settings, then Computer, and turn on access to your computer ("ask every time" is fine). Approve the kit folder when it asks. This feature is newer, so if it won't connect, check xAI's help pages |
| Command-line tools (Claude Code, Codex, Gemini CLI, Grok Build) | Open the tool inside the kit folder. These run in a terminal window and suit people comfortable with one |
| Any other AI app | Look for a desktop app that can read and write files in a folder you choose (often called connected folders, local files or workspace). The app's help pages will show how. If it can't, use the fallback below |

The website versions of these apps generally can't reach a folder on your computer, so use the desktop app.

Then:
1. **Finish connecting: paste this one line into the project's instructions** (or send it as your first message, if your app has no project instructions). It's what lets you just say hi in every new chat: "At the start of every chat, read AGENT-INSTRUCTIONS.md in the connected folder and follow it."
2. **Keep every work chat inside that project or folder.** That's what keeps your agent connected to your files and your rules
3. **On your phone:** some apps can reach the folder from your phone while the desktop app is open on your computer; others only work on the computer itself. Your app's help pages will say
4. **Check it worked:** in a new chat, ask "List the files in the kit folder." If your agent names files like AGENT-INSTRUCTIONS.md and GETTING-STARTED.md, you're connected

The kit also includes `CLAUDE.md`, `AGENTS.md` and `GEMINI.md`. Command-line tools read these automatically (Codex and Grok Build use `AGENTS.md`), and each one points to `AGENT-INSTRUCTIONS.md`. In the desktop apps, the project instruction above does the same job.

**Not paying yet?** You can still try the kit in a regular chat by attaching the kit folder instead of linking it. The catch is saving: your agent can't save to your computer, so work out with it how your changes come back to you each session and keep your own copy up to date. It works, with more legwork on your side, and it uses more of your plan's limits. Entry-level work (rating, comparing, prompts) runs fine this way, since most of it happens on the platform's page. Building and reviewing tasks means many files and is much easier with a linked folder. If you attach your `work\` folder, check your app's privacy setting first (step 2.5).

---

## 2.5 Check your AI app's privacy settings
Most AI apps have a setting for whether your chats can be used to train or improve their models. Your chats will sometimes include work material a platform treats as confidential (only ever on projects that allow AI help, per Gate 1), so take a minute to find that setting and choose what you're comfortable with. Many people turn it off for work. Your app's help pages will show where it is.

---

## 3. Recommended: open it in Obsidian
Obsidian is a free notes app that works directly on plain text files in a folder on your computer. Nothing gets locked inside the app; your files stay yours. In Obsidian, choose "Open folder as vault" and pick the kit folder. Everything your agent writes shows up there, with boxes you can check off as you verify. Without it, checking a box means typing an x between the brackets, and links show as plain text. That works, just less smoothly.

Why I recommend it: this is a personal preference that I ended up enjoying a lot. Because the kit is plain markdown (`.md`) files, Obsidian lets you open, read and edit anything in seconds, on your computer or phone. Markdown also converts easily to Word, PDF or other formats when you need them. If you'd like help setting it up, your agent will offer in your first session.

---

## 4. Read one file yourself
Take five minutes to read section 1 of `core\YOU-STAY-IN-CHARGE.md`, the gates. It's the short list of rules your agent always follows (the rest of that file is mostly for your agent), including the one that matters most: on any project that doesn't allow AI, it steps back. Keep `core\GLOSSARY.md` handy for any word that's new.

---

## 5. Your first session
Open a new chat inside your kit project (on the free route, a new chat with the kit attached) and say hi. (If your agent doesn't start asking about you, say **"Read AGENT-INSTRUCTIONS.md and let's get started"**, then add the line from step 2 so you don't need to again.) Your agent asks you a few questions about your background, your setup and how you like to work. Answer in your own words; skip anything you'd rather not share. The more it knows about your field, the better it helps.

After the interview, it helps with what comes next. If you're not on a platform yet, it goes over what to expect, looks at how AI is changing your field and the ones you're interested in, points you to the kinds of work that fit you best, shows you where to apply, and helps you get applications ready (you write and submit them yourself). While you wait to hear back, it can walk you through a practice job: you write a hard question from your own field, test it on an AI in a fresh chat, and see whether the model trips (often it won't at first, and that's part of the lesson).

**Tip: screenshots and copy-paste.** Showing your agent a screenshot or pasting text is often the quickest way to share what you see. On Windows, press Windows + Shift + S, drag a box around what you want, then paste it into the chat with Ctrl + V. (In Windows 11 you can set the Print Screen key to do the same: Settings, Accessibility, Keyboard.) On a Mac, press Command + Control + Shift + 4, drag a box, then paste with Command + V. To copy text, select it and press Ctrl + C (Command + C on a Mac).

---

## 6. When you get your first project
In a kit chat, tell your agent about it. The first thing it does is ask for that project's rules on AI use. Paste or point to them. From there it sets up a private folder for the platform and the project under `work\`, and walks you through the work one step at a time.

If it's a type of work the kit doesn't have a workflow for yet, your agent starts from the closest workflow plus the core habits, and writes down the steps that work as you go. After a job or two, that becomes the workflow for that project.

**Checking your agent's work:** for each job your agent writes a check sheet called VERIFY. Each line is one fact to check with your own eyes, with a link to the file to look at. Check the box when it's right (click it in Obsidian, or change `[ ]` to `[x]` in a text editor) and write what you found under the line when it isn't. Where a decision depends on a check, a **Call** line sits under it for your answer.

---

## 7. Making it yours
- Correct your agent whenever it does something you don't like. It writes the correction into `you\MY-RULES.md` so it sticks
- Want a kit rule to work differently? Tell your agent. It records your version in `you\` and follows that instead. It never edits the kit's own files, so your changes survive kit updates. You can edit kit files yourself if you want, but a kit update would replace those edits
- Everything in `you\` and `work\` is yours to read and edit any time
- **Say "wrap up" when you're done for the day** (or the word you picked in your first session). That's your agent's cue to save its notes and check the rules it added that day for conflicts
- **It keeps itself tidy.** About once a week it offers to consolidate all your rules: merging duplicates, fixing obvious conflicts, and asking you before changing anything that affects how the work is done. Replaced rules are kept in `_superseded\` folders as an archive. Only things nobody will ever need again go to a `_to_delete\` folder you empty when you like
- **Sharing improvements is optional.** If you find a better way to do a type of work, your agent can write it up as a workflow-only suggestion with everything personal and project-specific removed. You read it first and decide whether to send it. Nothing is ever sent automatically

---

## 8. Updating the kit later
Updates come as an **update package** on the kit's Releases page (https://github.com/OutcastOps/ops-starter-kit/releases). It never contains `you\` or `work\`, so it can't overwrite your profile or your work.
1. Copy your whole kit folder somewhere safe as a backup
2. Unzip the update package and copy everything in it into your kit folder, replacing the old files when asked. (Or put the unzipped update inside your kit folder and ask your agent to copy it in for you)
3. Tell your agent "I updated the kit." (On the free route, attach your updated folder with that message)

Use the update package, not a fresh full download. The full download comes with blank `you\` and `work\` folders, and copying those over yours would wipe them.

Your agent then compares the new kit files with your rules, fixes anything that no longer lines up, and asks you about any real conflicts before changing them.

---

## 9. Keep `you\` and `work\` private
Your `work\` folder holds your projects, which means confidential work material, and `you\` holds your personal details. Never share either, post them or send them to anyone, including me. If you use git, never push your copy to a public repository.

- Work on your own computer with a login password, never a shared or public one
- Turn on device encryption: BitLocker or Device Encryption on Windows, FileVault on Mac. It keeps your files unreadable if the computer is lost or stolen
- If your kit folder syncs to a cloud drive (step 1), your project material syncs there too. Check that the platform's terms are fine with that
