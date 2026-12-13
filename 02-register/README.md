# The registers

Four CSV files that open in Excel, Google Sheets or any text editor. The assistant keeps them;
the owner confirms every entry. Keep old rows and mark them `retired` rather than deleting them.

## ai-systems.csv: every AI tool the company uses

| Column | What goes in it |
| --- | --- |
| `id` | `S01`, `S02` and so on |
| `tool` | The product name, such as "ChatGPT Team" or "Copilot in Outlook" |
| `supplier` | The company that provides it |
| `used_for` | What staff use it for, in a few words |
| `used_by_role` | Which roles use it |
| `information_that_goes_in` | The kinds of information staff put into it. Flag personal or confidential information. |
| `account_type` | `company`, `personal` or `free` |
| `data_location` | Where the supplier says the data is stored and processed, or `unknown` |
| `trains_on_our_data` | `yes`, `no` or `unknown`, from the supplier's terms or settings |
| `terms_checked_date` | When someone last read the supplier's terms or settings |
| `owner_role` | The role that answers for this tool |
| `status` | `approved`, `trial`, `not approved` or `retired` |
| `date_added`, `last_reviewed` | Dates as `YYYY-MM-DD` |
| `notes` | Anything else, dated |

## risks.csv: what could go wrong, and what you do about it

| Column | What goes in it |
| --- | --- |
| `id` | `R01`, `R02` and so on |
| `system_id` | The tool it relates to (`S01`), or `all` |
| `risk` | One sentence: what could go wrong |
| `who_could_be_affected` | Customers, staff, applicants, the public, the company |
| `likelihood_1to3` | 1 unlikely, 2 possible, 3 likely |
| `impact_1to3` | 1 minor, 2 noticeable, 3 serious |
| `score` | Likelihood × impact |
| `safeguard` | What you do to prevent it or catch it |
| `owner_role` | Who makes sure the safeguard happens |
| `status` | `open`, `managed`, `accepted` or `retired` |
| `date_added`, `last_reviewed` | Dates as `YYYY-MM-DD` |

How to read the score: 6 to 9 means act now and tell the owner. 3 or 4 means put a safeguard in
place and watch it. 1 or 2 means accept it and write down why.

## incidents.csv: when AI got something wrong that mattered

| Column | What goes in it |
| --- | --- |
| `id` | `I01`, `I02` and so on |
| `date` | When it happened or was found |
| `system_id` | The tool involved |
| `what_happened` | Plain facts, no names |
| `who_was_affected` | By role or group |
| `what_we_did` | The fix, and who did it (by role) |
| `customer_told` | `yes`, `no` or `not needed`, with the reason in `lesson` if `no` |
| `lesson` | What changes so it doesn't happen again |
| `closed_date` | When the fix was confirmed |

## reviews.csv: a record that the checks happened

| Column | What goes in it |
| --- | --- |
| `date` | Date of the check or review |
| `type` | `monthly` or `quarterly` |
| `done_by_role`, `approved_by_role` | Who did it and who signed it off |
| `findings` | What you found, in a sentence or two |
| `actions_raised` | Action numbers added to `STATUS.md` |
