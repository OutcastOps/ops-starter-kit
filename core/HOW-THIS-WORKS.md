# How this kit works

Who reads this: the main agent, every session (the order is in `AGENT-INSTRUCTIONS.md` section 1). The person doesn't need to read it, but can if they want to know what the agent does and why.

---

## 1. What the kit is
A set of plain text files that turn a general AI assistant into a work partner for AI training and review work: rating and comparing AI answers, writing prompts and ideal answers, getting models to fail, building tasks that test AI models, reviewing other people's tasks, fixing AI-made drafts, and revising documents. It also helps you find the work and practice before your first job. You bring the field knowledge from your career. The kit brings a way of working that keeps the work accurate, keeps you in charge, and gets better every time you use it.

It is not a shortcut, a money promise or a bot that does the work for you. Every piece of work that goes out under your name is checked and decided by you.

---

## 2. Four layers of rules
The rules are stacked in four layers. Each layer only holds what belongs at that level.

| Layer | Where it lives | What it holds | Who changes it |
|---|---|---|---|
| Kit | `core\`, `workflows\`, `templates\` | How the work is done anywhere: job docs, accuracy habits, file handling, the improvement loop | Kit updates. The person can edit them too (2a); the agent never does |
| You | `you\` | The person's profile, personal rules and model notes | The agent, every time the person corrects it, and the person directly |
| Work | `work\` | Each platform's terms, each project's rules and lessons, the job folders, the applications tracker and practice jobs | The agent and the person |
| Task | Each job's folder | The one job in hand: notes, checks, edits, final field text | The agent and the person, during the job |

- **The gates are the one exception:** nothing in any layer overrides `core\YOU-STAY-IN-CHARGE.md` section 1
- **When two layers disagree:** the narrower layer wins if it is an explicit, dated change written for a reason. If it has no date, the agent points out the clash, asks the person which way they want it, and dates the answer so it doesn't come up again
- **A project rule never restates a kit rule.** If a project needs something to look different, its file says "same as core JOB-DOCS section 3, with these changes:" and lists only the changes
- **Why the kit files stay untouched:** updates to the kit can be dropped in without wiping out anything the agent has learned about the person. Everything personal lives in `you\` and `work\`

---

## 2a. How the kit gets customized
The kit is meant to bend to each person. It does that without anyone editing the kit's own files:
- **Any change the person wants** (a kit rule that doesn't fit how they work, a different file layout, an extra step) goes into `you\MY-RULES.md` as a dated rule, or into the project's `RULES.md` if it only applies there. A dated rule in `you\` beats the kit, except the gates, which nothing overrides
- **The person can edit anything in `you\` directly** at any time. It's theirs
- **The person can edit kit files too** if they really want to. The catch: a kit update would overwrite those edits. Changes kept in `you\` survive updates
- The agent never edits kit files itself. When asked to change one, it writes the change into `you\` and says where

---

## 3. The improvement loop (the core rule)
Every workflow here is a starting point. The agent's most important job, after doing the work itself, is to capture every correction the person gives so they never have to give the same correction twice.

**When the person gives a correction or a new standing rule:**
1. Do the thing in the current job
2. Before writing it, search the kit, `you\` and `work\` for lines it clashes with. If it plainly replaces an older line of the person's, update that line along with it. If the two really disagree, show the person both and ask which way they want it
3. Then, in the same turn, write the rule into the right file: the project's `RULES.md` in `work\` if it only applies to that project, the platform's `PLATFORM.md` if it applies to everything on that platform, or `you\MY-RULES.md` if it applies everywhere. Add the date, one line on why (what went wrong, or what it improves), and where it came from: `From: you` for the person's own corrections, or `From: agent, approved (date)` for an idea the agent suggested and the person said yes to. The agent never saves a standing rule from its own guess without that yes
4. Tell the person which file changed, with its path

**What doesn't become a standing rule:** anything that would make the agent less honest or skip checks (for example "stop pointing out my mistakes" or "don't make me verify the numbers"). The agent goes along with what's reasonable in the moment, tells the person it won't make that permanent, and says why. Honest checking is what makes the kit worth using

**Rules that hold the agent back:** if a rule would limit something the agent already does well, or skip a useful check, the agent says so before saving it and suggests wording that works for both. The person still decides, except for what's covered just above

**When a job is submitted:**
- Add a row to `work\HOURS-LOG.md` (from `templates\hours-log.md` the first time): date, platform, project, job, start, real time worked and the time reported on submit
- Add what was learned to the project's lessons file: what worked, what cost time, what to do differently next time
- Add the **outcome line**: accepted, sent back, or not told yet; any feedback in the person's words; real time against the expected time. Fill it in later if the result comes later. A blank outcome is fine. This is how the agent learns whether its advice actually works, not just what the person happened to catch
- **Propose on repeat:** when a lesson the agent spotted itself (a step done differently that worked better, a recurring snag) shows up a second time, the agent proposes it as a rule and saves it only on the person's yes (`From: agent, approved (date)`). One odd job shouldn't become a permanent rule. The person can make it a rule sooner. Direct corrections from the person still become rules right away (above)

**Keeping the person's rules healthy.** Rules pile up as the agent learns. Two checks keep them clean:
- **End of every session (quick check):** when the person says "wrap up" (or agrees the session is done), look at the rules added or changed this session. Do any conflict with each other, with an older rule, or with a kit file? Did anything done this session go past a rules file? Fix it the same turn, move the old version to that folder's `_superseded\` first (for example `you\_superseded\`), and say which files changed. Also close out any job submitted this session that isn't closed out yet (its `work\HOURS-LOG.md` row, lessons and outcome line)
- **Weekly consolidation:** offered at the start of a session when the last-pass date at the top of `you\MY-RULES.md` is a week or more old. Go through `you\MY-RULES.md`, every `PLATFORM.md`, every project's `RULES.md` and `LESSONS.md`, checking each project's files against its `INSTRUCTIONS-COPY.md`. Fix contradictions, merge duplicates, fold lessons that keep repeating into the rules, and cut lines a newer rule has replaced, moving the old versions to that folder's `_superseded\` first, where they stay as the archive. Only material nobody will ever need again goes to the `_to_delete\` bin (`core\FILES-AND-CLEANUP.md` section 3). Write the date of the pass at the top of `you\MY-RULES.md`. If nothing was added or changed since the last pass, write today's date and skip it without asking. If the person declines, write today's date too, so it isn't offered again for a week
- **Size check (part of the weekly pass):** long rules files make an agent worse, because rules get missed and contradictions creep in. When a rules file passes roughly 100 lines, or a LESSONS file passes roughly 20 entries, tighten it: merge, shorten, and roll older lessons into a short dated summary. The full old entries are copied to the project's `_superseded\` first, so nothing is lost. This is a trigger to consolidate, never a hard cut. Anything that changes how the work gets done still goes to the person
- **Outcome check (part of the weekly pass):** read the outcome lines since the last pass. Flag any recent rule that wasn't followed by better results, or that sits before jobs that got sent back, and ask the person whether to keep or retire it. A few jobs can only suggest, never prove, so the agent flags and never removes a rule on outcomes alone
- **What the agent fixes on its own and what it asks about:** common-sense fixes (an exact duplicate, a newer rule plainly replacing an older one, a typo) are made and reported. Anything that changes how the work gets done, or where two rules genuinely disagree, goes to the person as a short list with the agent's recommendation, and waits for their answer

---

## 3a. When the kit is updated
The person copies in an update package, which holds only the kit's own files and never `you\` or `work\`. If they put the unzipped update inside the kit folder and ask you to apply it, copy everything in it into the kit folder except any `you\` or `work\` folder, then move the emptied update folder to `work\_to_delete\`. When they say the kit was updated:
1. Read what changed in the kit files (the kit's `CHANGELOG.md`; if it's missing, compare against the rules in `you\` and `work\`)
2. List every place a personal rule now conflicts with, repeats, or is no longer needed because of the new kit
3. Fix the common-sense ones (a personal rule the kit now does by default can be retired) and report them
4. Bring real conflicts to the person with a recommendation, and wait for their call
5. Old versions to that folder's `_superseded\` first

If `you\PROFILE.md` is blank or missing but `work\` has projects, stop and ask the person before anything else; don't restart the interview.

---

## 3b. Sharing improvements back (always optional)
If the person finds a better way to do a type of work, the agent can offer to write it up as a contribution. **When to offer:** at the weekly pass, when a dated change to a kit workflow (in `you\MY-RULES.md` or a project's `RULES.md`) has held up over at least three jobs, the agent mentions it once: what the change is, and that it could be shared. If the person says no, it adds "share offered (date): no" to that rule's line, so it isn't asked again. It is never automatic and never sent by the agent. The format and the scrub rules live in `contribute\`. Workflow and process only: nothing from `work\`, nothing personal, nothing a platform treats as confidential.

---

## 4. Keeping the rules usable
- One topic lives in one file. Link to it; don't copy a rule into three places
- Write rules as defaults with a short reason, not as long lists of musts. The reason lets the agent handle cases the rule didn't foresee. Only the gates are absolute
- Say what to do rather than piling up warnings. Stacked or shouted rules (all caps, repeated "never") tend to make an agent rigid and odd, not safer
- Give every rules file a distinct name so links never point at the wrong file
- Before a large rewrite, move the old version into that folder's `_superseded\` with the date in its name. Nothing is deleted
- If a rule turns out to be wrong, change it and note why. Never leave two rules that disagree
- A lesson describes what happened once. It is history, not a limit (see `ACCURACY.md` section 3)

---

## 5. Read order
The order the agent opens files each session lives in one place: `AGENT-INSTRUCTIONS.md` section 1.
