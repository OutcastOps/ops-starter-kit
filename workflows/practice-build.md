# Workflow: practice build

A made-up practice job you do with your agent before real work. You write a hard question from your own field, test it on an AI model in a fresh chat, and see where the model trips. Along the way you learn how the kit's job files work.

Status: written from general practice, not yet tested with a real person.

**What this teaches, and what it doesn't.** It teaches the kit's habits: one folder per job, deciding the right answer before testing, checking every claim with your own eyes, and reading why a model failed. It doesn't teach you how to pass any platform's qualification. Those are done alone, with no AI, unless the test itself explicitly allows it.

**Why the AI-use gate doesn't apply here.** Gate 1 is about platform projects. This uses only your own made-up material, so there's no project rule to check. Never use real task material from a platform for practice.

---

## 1. Set up
1. Make `work\_practice\01-(short name)\` by copying only what a practice job uses from `templates\job\`: NOTES, VERIFY, SUBMIT-FIELDS and `Runs\`. In NOTES, leave out the parts a practice job won't use (Platform, Project, AI use, Trap list, Drafts). Practice jobs live in `work\_practice\`, apart from real platforms
2. Log the start in NOTES. Practice time isn't work time, but tracking it shows how long a real job might take you

---

## 2. Pick the problem
The agent asks first whether you have an idea of your own. If you do, it builds on yours. If you want options, it pitches freely from `you\PROFILE.md`, including nearby fields you could still judge. Good practice problems come from places in your field where a smart outsider gets it wrong:
- A rule of thumb that has an important exception
- A number that needs local or hands-on knowledge (a code requirement, a typical tolerance, a standard time)
- A decision where the obvious answer is a known mistake
- A situation with one detail that changes everything

Pick one with a single clear right answer that you could defend to a colleague.

---

## 3. Write the question and the answer facts
1. **You write the question,** in your own words, the way someone would really ask it. Type it in the chat and the agent saves it unchanged in SUBMIT-FIELDS under "Question", the same place a real build keeps its task text. This is where you build the own-words habit many projects require, so the agent comments rather than rewrites: is the ask clear, is there one right answer, does anything give it away? If you ask for wording ideas, it can offer some. It's practice
2. **You list the answer facts.** Tell the agent, and it saves them in NOTES under "Answer facts". For practice, two parts are enough: the correct answer, and the wrong answer you expect a model to give. (`templates\answer-facts.md` has the full format real jobs use.) The agent checks that each fact can be checked

---

## 4. Test it
1. **Open a fresh chat with nothing loaded:** outside your kit project, or in a different AI app if you have one. If your app has memory or a temporary-chat option, use a temporary chat or turn memory off, so it isn't helped by anything it knows about you
2. Paste **only the question.** Nothing else
3. Copy the whole reply and paste it back into your kit chat. The agent saves it unchanged in its own folder (`Runs\run1\`, `Runs\run2\`, ...) with which app and model answered. Use a new fresh chat for each run. Two or three runs is plenty, or try a second model if you have one

On real projects, testing happens only through the platform's own tools, and real task material goes only where the project allows. A fresh outside chat is for practice with your own material.

---

## 5. Grade and read the miss
1. The agent writes a VERIFY round: one line per answer fact per run, quoting where the run got it right or wrong. You check each line yourself
2. For each miss, work out **why** with your agent: did the model skip a detail, apply a general rule where your field has an exception, slip on math, or confidently guess? Write it in NOTES
3. A mistake you'd expect to see again goes into `you\MODEL-NOTES.md`

If every run got it right, that's normal and useful: current models are good, and seeing what they handle is part of the lesson. Section 6 is what to do next.

---

## 6. Make it harder, fairly (optional)
If every run got it right, make the question harder without making it unfair. Add a realistic detail that changes the answer, or remove a hint. Then check: could a second answer also be defended? If yes, tighten the question until there's one right answer. Test again. Two or three rounds is plenty for practice.

---

## 7. Finish the practice job
- A few lines in NOTES: what tripped the model, what you'd do differently, and how long it took
- Keep the folder as a reference for real jobs, or move it to `_to_delete\` when you're done with it
- When real work comes, the habits carry over: the four job files, answer facts before testing, and checking every claim yourself
