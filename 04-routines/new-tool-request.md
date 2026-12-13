# New AI tool request

Use this when someone wants a new AI tool, or wants to switch on an AI feature in software the
company already uses.

## Ask the person who wants it

1. What's the tool, and who supplies it?
2. What will you use it for? What does it save or improve?
3. What information will go into it? Any personal or confidential information?
4. Will it make or suggest decisions about people?
5. Is there a free version, a paid version and a business version? Which one are you asking for?

## The assistant then checks, from the supplier's own pages

1. Where the supplier stores and processes the data.
2. Whether it uses your inputs to train its models by default, and how to turn that off.
3. Whether a business agreement or data processing agreement is available.
4. Whether any entry in `05-tracker/ai-rules-tracker.md` applies. For example, sending personal
   information about people in Quebec to a supplier outside Quebec needs a privacy assessment
   first.

Link each answer to the page it came from. If an answer can't be found, write `unknown`.

## The owner decides

The assistant summarizes the request and the checks on one screen and recommends approve, trial
(with an end date) or decline. The owner decides. Then:

1. Add the tool to `02-register/ai-systems.csv` with the decision as its status.
2. Add its main risks to `02-register/risks.csv`.
3. Tell the person who asked, and update `STATUS.md`.
