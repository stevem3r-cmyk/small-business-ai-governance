# Monthly check

About 20 minutes of the owner's time. The assistant prepares everything first.

## The assistant prepares

1. Read `STATUS.md` and list any open actions that are due or overdue.
2. Open `05-tracker/ai-rules-tracker.md`. For each entry marked as applying to this company,
   check its source for changes since the last check. Update the status and the
   `Last checked` date. List anything new or changed.
3. List any AI tool in `02-register/ai-systems.csv` whose `terms_checked_date` is more than
   12 months old, and any tool with status `trial` for more than 60 days.
4. List any risk in `02-register/risks.csv` with a score of 6 or more that is still `open`.
5. List any incident in `02-register/incidents.csv` without a `closed_date`.

## Then ask the owner

1. Has anyone started using an AI tool, or an AI feature in existing software, that isn't on
   the list?
2. Has a customer, insurer or partner asked about AI since the last check?
3. Has anything gone wrong with AI that wasn't reported?

## Close the check

1. Add or update rows from the answers, once the owner confirms them.
2. Add one row to `02-register/reviews.csv` with type `monthly`.
3. Update `STATUS.md`, including the date of the next monthly check.
4. Tell the owner in three lines: what changed, what's due, any question only they can answer.
