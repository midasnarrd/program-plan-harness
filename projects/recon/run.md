# Run file: Recon program plan

To start, type in Claude Code: `Read projects/recon/run.md and follow it.`

Use this harness as it is. Don't add skills, folders or config files, except where a step below says so.

## Step 1: Check the setup

Read `CLAUDE.md`, both files in `.claude/agents/`, `templates/program-plan.md` and `projects/recon/project.md`. If something would stop the run or make the plan wrong, tell the user and stop.

If `program-plan.md` already exists, follow CLAUDE.md: ask whether to carry on or start again.

## Step 2: Prepare the inputs

Work in `projects/recon/inputs/`. Add converted copies there. Never change or delete an original. Skip a conversion that is already done and complete.

1. **Word file (.docx).** This should be the setup PRD. If it isn't, tell the user and stop. Convert all of it to `prd-setup.md`, keeping headings and tables. Save its pictures in `prd-setup-images/` and mark in the text where each one belongs.
2. **Flow diagram (.drawio).** Convert it to `process-flow.md`: every page, every box, and every arrow as "from -> to" with its label.
3. **Functional specification (.html and .md).** The .md is the source. Compare the two. If the .html has content the .md lacks, save only that content in `functional-spec-html-extra.md`, marked as older.

If a conversion fails, or needs something installed, tell the user and stop.

## Step 3: Fill in project.md

In the input list, point to the .md specifications and the converted files. Write TBD for any version you can't find.

## Step 4: Build the plan

Follow "How to run" in CLAUDE.md, with these differences:

- Don't pause after the requirements. Run the planner for the first part, then run it again for the remaining sections, then run the checker.
- Tell both agents to read the files listed in project.md, including the pictures, and to skip the .docx, .drawio and .html originals.
- Start from the two specifications, not the PRD. The PRD covers only setup.

Stop only if a must-have specification is missing or the second check fails.

## Step 5: Report

Tell the user in plain words, and save the same text as `projects/recon/run-summary.md`:

- what was converted, and anything lost in conversion
- the check result
- requirements per document
- the epic list
- the top three dependencies, risks and gaps
- the decisions the user needs to make
