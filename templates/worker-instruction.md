# INSTRUCTION-NN: (what it builds)

One instruction builds one file (or one fix). Fixes are new numbered instructions, never edits to one that has already been run. Every value comes from BRIEF.md.

## Message to send the worker
```
Run only worker\_build\INSTRUCTION-NN_(name).md. Do not run any other instruction file. Stop when the check file is written.
```

## Build
(file name, in `worker\input-files\`. Finished files are copied from there to the job's `inputs\` folder before testing)

## What it is
(the document, who made it, when, and why it exists in the scenario)

## Contents
1. (values from BRIEF only)

## Rules for this file
- (file-specific rules only; standing rules are in WORKER-RULES.md)

## Check file
Write `worker\_build\CHECK-NN_(name).md`: (what to list, recompute and confirm against BRIEF)
