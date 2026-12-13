# When AI gets something wrong

An incident is any time AI output caused, or nearly caused, harm to a customer, a staff member,
someone outside the company or the company itself. Examples: a wrong figure in a quote that went
out, a customer's personal information pasted into an unapproved tool, a chatbot giving a
customer a wrong answer.

## Straight away (the same day)

1. Stop the harm: correct the document, recall the email, pause the tool if needed.
2. Tell the person named in the staff rules.
3. The assistant opens a row in `02-register/incidents.csv` with the plain facts and no names.

## Within a week

1. Work out what happened and why. Was the safeguard in `02-register/risks.csv` missing, or was
   it there and not followed?
2. Decide whether a customer or anyone affected needs to be told. If personal information was
   involved, ask whether privacy law requires notice. When in doubt, ask a lawyer.
3. Record what was done and the lesson. Update the risk rating and safeguard if needed.

## Close it

Once the fix is confirmed, fill in `closed_date` and add an action to `STATUS.md` if a rule or
safeguard changes. The next quarterly review looks back at every incident.
