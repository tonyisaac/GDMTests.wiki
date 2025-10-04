# Search Criteria in Grandma Database Manager

## Manual Edits

| Record Type | Action | Auto-Populated Criteria | Purpose | Notes |
| :------- | :------- | :------ | :------- | :------- |
| Individual | Lookup by ID | ID, Name, Birth Year, Father, Mother, Spouse, Sex | Find potential duplicates | Navigating to an individual that i already know exists and that i want to edit. Sometimes the ID field supercedes the other autofilled fields which is great, but sometimes it doesn't. |
| Individual | Add Parent Family | | Find potential parent families already in the system | I couldn’t find a good example of where the fields autofill for potential parents. When I’m adding a parent family it’s usually when a submitter has already provided me the IDs of the parents that need to be added (and often any duplicates are also provided to me at the same time) |
| Individual | Select Parent Family | Father, Mother, Marriage Year | Find potential parent families with similar names | i would use this – the hover textblock is very helpful in this scenario |
| Individual | Add Spouse Family | | Find potential spouse families already in the system | I couldn’t find a good example of where the fields autofill for potential spouse families |
| Individual | Select Spouse Family | Husband, Wife, Marriage Year | Find potential spouse families with similar names | Maybe this needs to be broader because the most common case of duplicates is one of the spouses missing a surname or first name. If you’re autofilling full name of the spouse then partial name duplicates won’t be found. Marriage year is also rarely in place for duplicates that are commonly reported to us by submitters<br>Example from a submitter:<br>#1236105/#1347895 Peter Thiessen<br>married June 25, 1989<br>to #1236094/#1347896 Barbara Helen Dyck |
| Family | Lookup by ID | ID, Father, Mother, Marriage Year, Children | Find potential duplicates | No editors that i know of, use family ID. This is a GED number that we don’t see in BK7 nor can we search by it in BK7 (or at least I’m not aware of how we would search by it in BK7) |
| Family | Add Spouse | | Find potential spouses already in the system | It’s unclear to me how autofilling the man’s surname when clicking ‘add wife’ helps us, since we always use a woman’s maiden name in women’s records. But furthermore, it’s much more common for us to find a wife by her first name+duplicatehusband name or duplicatechildren. |
| Family | Select Spouse | Name, Birth Year | Find potential spouses with similar names |
| Family | Add Child | | Find potential children already in the system |
| Family | Select Child | Name, Birth Year | Find potential children with similar names |
| Source | Lookup by ID | ID, Title, Author | Find potential duplicates |
| Repository | Lookup by ID | ID, Name, Address, Email | Find potential duplicates |
| Place | Lookup | ID, Name, Latitude, Longitude | Find potential duplicates 