1. Allow injection of a .json file with only these elements within a "tree" element
"[account_name]"
"root_type"
"account_number"
"account_type"
"is_group"

2. Add the following elements to each account:
"comment": ["Comment 1 is about this...", "Comment 2 is about that..."]
"tags": ["IFRS", "SAT", "GEV", ...]

Comment will be inserted first in the list is most recent comment.

Tags first in the list is the topmost TAG.