# Glossary

Who reads this: you (the person), whenever a word in the kit is new, and your agent, so it uses these words the same way. Plain meanings, as the kit uses them.

---

## 1. People and agents
| Word | What it means here |
|---|---|
| The person | You, the human. The kit always calls you "the person" and the AI "the agent" |
| Agent, main agent | The AI you talk to every session through your AI app. It reads the kit, keeps your notes, checks the work and directs any other agent. The kit says "agent" for short. If you only ever use one agent, this is it |
| Worker agent | Optional, and most people never need one. A second agent that only builds files from exact written instructions, so big build jobs stay organized. Usually you'd only use one when a project requires a specific tool, which then works only in that project's folder. Your main agent writes the instructions and checks what comes back |
| Reviewer agent | Optional. A fresh agent that checks finished work it didn't produce. The easiest way is a subagent or a new chat your main agent starts, on a model as strong as the main one or stronger (if you already use the top model, a fresh chat of the same model works). It does its own review before seeing the main agent's, so it isn't just agreeing. A different AI app works too, with more setup. It uses extra usage, so your agent only suggests it and waits for your go |
| Platform tools | AI checkers or helpers built into a platform's own work page (some projects require running them). They belong to the platform, not you. Your agent reads what they report, but their results never replace your own checks |
| Desktop app | The version of an AI app you install on your computer. Usually the only version that can work with a folder on your computer |
| Command-line tool | An AI tool you run by typing in a terminal window. Powerful, but meant for people comfortable with one |
| Session | One sitting with your agent, from opening a chat to saying "wrap up" (or the word you picked instead) |
| Temporary chat | A chat mode some apps have that doesn't remember you or save to your history. Useful for testing a model fresh |
| Model | The AI underneath an app (apps often let you pick between models). Your work often involves testing models |

---

## 2. Work words
| Word | What it means here |
|---|---|
| Platform | A company that pays people for AI training work |
| Project | One line of work on a platform, with its own instructions and rules. Not the same as your kit project |
| Kit project | The project or folder in your AI app that's linked to the kit folder. Every work chat happens inside it |
| Gate | One of the three rules your agent never breaks (`core\YOU-STAY-IN-CHARGE.md`) |
| Qualification, assessment | A test a platform gives before letting you onto work. Done alone, with no AI, unless the test itself explicitly allows it |
| Own words | Text you write yourself. Many projects require certain fields to be your own writing, and the agent never drafts those |
| Job | One unit of work you do and submit on a project. Each job gets its own folder. For short tasks (rating, comparing), one sitting counts as one job |
| Task | What a job hands you or asks you to make: usually a prompt, sometimes with files |
| Prompt | The request given to an AI model |
| Run | One time a model answers a prompt. Tests often use several runs |
| Turn | One message and its reply in a chat |
| Multi-turn | Work that happens over a back-and-forth conversation with a model, often within a set number of turns |
| Side-by-side | Work where two models answer the same prompt and you compare them |
| Failure | A model getting something wrong in a way that can be shown and checked |
| Trap | A detail planted in a task's files that a careless answer gets wrong. Real work has these naturally; a good task has them on purpose |
| Answer facts | The list of facts a correct answer must contain, used to grade runs |
| Grading criteria | The checklist a project uses to grade an answer or a deliverable |
| Deliverable | A finished file the job asks for (a spreadsheet, a memo, a deck) |
| Failure-type check | Listing the kinds of mistakes your last few tasks tested, so you can pick a fresh one when you want to |
| Fairness audit | Checking that a task has one clear right answer and doesn't trick a model unfairly |

---

## 3. The kit's files
| Word | What it means here |
|---|---|
| NOTES | A job's running notes. Mostly your agent's, for keeping track |
| VERIFY | A job's check sheet. One fact per line for you to check with your own eyes. Check the box when it's right; write a note under it when it isn't |
| Call | A line under a VERIFY check where you make the decision that check settles |
| Round | One pass of checks or changes. New rounds go at the bottom of VERIFY and EDITS |
| Brief | On build jobs, the plan holding every name, date and number the built files use. Its own file in the worker's folder when a worker agent builds; otherwise a section in NOTES |
| Close-out | The steps that finish a job: time logged, outcome and lessons written, files tidied |
| EDITS | A job's list of changes to make, step by step, with exact wording |
| SUBMIT-FIELDS | The final text for every field you'll submit, in your own words where the project requires it |
| `you\` | Your profile and your personal rules. Private |
| `work\` | Your platforms, projects and jobs. Private |
| `_superseded\` | Where old versions of a file go before it's rewritten. Nothing is lost |
| `_to_delete\` | A bin for things nobody needs any more. You empty it when you like |
| Wrap up | What you say when you're done for the day (you can pick another word at setup). Your agent saves its notes and checks the rules it added |
| Weekly pass | Your agent's once-a-week tidy-up of your rules files. It offers it when a week has gone by |

---

## 4. Computer words
| Word | What it means here |
|---|---|
| Markdown, `.md` | Plain text files with light formatting (`#` for headings, `- [ ]` for a checkbox). They open in any text editor |
| Obsidian | A free notes app that shows `.md` files nicely and lets you check boxes with a click |
| Vault | Obsidian's word for a folder it has open |
| Paths and slashes | The kit writes folder paths with `\`, the Windows way. On a Mac or Linux the same path uses `/`. Same folders either way |
| Zip | A single compressed file that holds several files, often how jobs get uploaded |
| File hash | A fingerprint of a file's exact contents. Two files with the same hash are identical, which is how your agent checks an upload matches what was tested |
| Document properties, metadata | Hidden details saved inside a file, like the author's name or the computer's user name |
| By script | Your agent making a change by running a small program instead of by hand, so it can be repeated exactly. Needs an agent that can run code |
