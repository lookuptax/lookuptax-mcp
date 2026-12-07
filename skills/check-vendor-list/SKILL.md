---
name: check-vendor-list
description: Validate every tax ID or VAT number in a vendor, supplier or customer list (CSV, spreadsheet export or pasted table) with LookupTax and write the results back as a new file. Use when the user asks to clean, audit or check the tax IDs in a list or master data file.
---

# Check the tax IDs in a vendor or customer list

1. Read the file and find the tax ID column and the country column. If there is no country column,
   take the country from a prefix such as `DE` or `FR`, or ask. Show the user the columns you will
   use and how many rows have a tax ID.
2. Tell the user how many credits the run will use (1 per tax ID) and wait for them to agree.
   Skip blank cells and exact duplicates, and say how many you skipped.
3. Call `validate_many` in chunks of up to 200. If the user has an Enterprise plan and more than
   1,000 numbers, offer `batch_submit` instead and check it with `batch_status`.
4. Write a copy of the file with these columns added. Never overwrite the original.
   - `lookuptax_status`: `result.status` (VALID, INVALID, UNVERIFIED, INDETERMINATE, UNSUPPORTED)
   - `lookuptax_reason`: `result.reason`, empty when valid
   - `lookuptax_registered_name`: the registered name, when the register returns one
   - `lookuptax_checked_at`: the time of the check
5. Summarise: counts per status, then list the INVALID rows. List INDETERMINATE rows separately as
   "register did not answer, try again later". Never count them as invalid.
