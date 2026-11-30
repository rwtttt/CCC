# Follow-up finder

A small Python tool I made in CCC's pre-apprenticeship program. It reads my contact file and tells me who I need to follow up with, so nobody waits more than 7 days to hear back from me.

## What it does

- Counts how many contacts are in each pipeline stage
- Skips rows with no stage and tells me how many it skipped
- Flags possible duplicates (same first name at the same company) so I can check them by hand
- Lists contacts in Outreach or Connected whose last touch was 7 or more days ago
- Gives a "touch by" date for everyone else. If that date lands on a weekend or US holiday, it moves to the day before. Holidays come from the free Nager.Date API.
- Prints "Nobody is due today" when nobody is due

## How to run it

You need Python 3 and an internet connection. Nothing to install.

1. Open this repository in a GitHub Codespace (green Code button, then Codespaces, then Create codespace).
2. Open the terminal at the bottom of the screen. If you don't see it, press Ctrl + ` (the key above Tab).
3. Type `python3 follow_up_finder.py` and press Enter.
4. It reads `sample_contacts.csv` and prints the results.

If the holiday site can't be reached, the tool still runs. It just skips the holiday check and says so.

## What it does not do

- It never sends a message or contacts anyone.
- It does not connect to my CRM, LinkedIn, or email.
- It does not change any file or record. It only reads and prints.

## Privacy

Every row in `sample_contacts.csv` is made up. Real contact data never goes in this repository. The `.gitignore` file tells Git to ignore my `private/` folder, and I tested that with a fake file before my first commit.

## What I would add next

- Look up holidays for the current year instead of always using 2026
- Explain each part of the output for new readers