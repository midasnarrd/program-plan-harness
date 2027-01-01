# Project: Recon Modernisation

Pause after requirements: YES

## Inputs

Put the files in `inputs/`. Fill in the file name and version for each.

| Input | File name | Version | Final or draft | Must have |
|---|---|---|---|---|
| Functional specification (from code) | TBD | TBD | Draft | Yes |
| Pattern and matching rule engine specification (from code) | TBD | TBD | Draft | Yes |
| PRD from PMG (covers setup only) | TBD | TBD | Draft | No |
| Overall flow diagram from PMG (export the draw.io file as PDF or PNG) | TBD | TBD | Draft | No |
| Base end-to-end design | TBD | TBD | Not ready | No |
| Project charter | TBD | TBD | Not ready | No |

## Allowed owners

Use only these names or teams. Otherwise write TBD.

| Area | Owner |
|---|---|
| Product and PRD | PMG |
| Engineering | Engineering Head |
| Reverse-engineered specs | Engineering Manager |
| Architecture and design | Architect |
| QA | QA team |
| Operations | Operations |
| Program plan | Program lead |

## Known dependencies

Drafted from what the program lead has shared. Not yet confirmed. All must appear in section 5 of the plan.

| ID | What waits | Waits for | Hard or soft | Who provides it | Status |
|---|---|---|---|---|---|
| KD-1 | Start of engineering work | Full PRD, not only setup | Hard | PMG | Open |
| KD-2 | Start of engineering work | Filled project charter | Hard | PMG | Open |
| KD-3 | Final design | Full PRD | Hard | PMG | Open |
| KD-4 | Final specs | Rest of the discussion between Engineering and PMG | Hard | Engineering Manager, PMG | Open |
| KD-5 | Matching rule stories | PMG confirming the matching decisions | Soft | PMG | Open |
| KD-6 | Any committed date | How the current system is run: manual steps, settings, touch points | Hard | Operations | Open |
| KD-7 | Any committed date | End goal and value of the project | Hard | PMG, through the charter | Open |

## Project rules

1. No dates are agreed. Every date is TBD.
2. No existing matching rule may be skipped. Every one appears in section 3 and is covered by a story. Matching decisions stay open until PMG confirms them.
3. The two specs describe how the **current** system works, not what the new one should do. If no input says whether a behaviour is kept, changed or dropped, record that as a gap. Group similar ones.
4. The base design is for alignment only. Don't treat it as agreed.
5. QA has at least one story in every milestone.

## Done means

- Every requirement in the inputs is in the plan, with a story or a reason.
- Any five stories can be traced to their source in about a minute.
- Every missing or unconfirmed input shows up as a gap.
- The checker says PASS, and the program lead approves.
