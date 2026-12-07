---
name: validate-tax-ids
description: Check whether business tax IDs and VAT numbers are valid using LookupTax. Use when the user asks to verify, check or validate a company's VAT, GST, ABN or other business tax number.
---

# Validate business tax IDs with LookupTax

- Use `validate` for one number and `validate_many` for a list (up to 200). Each number costs the user 1 LookupTax credit, so check only the numbers the user asked about.
- Pass the country as an ISO code (`DE`, `GB`, `AU`). If the user gives a number with a country prefix such as `DE129274202`, the country is `DE`. Ask when the country is unclear.
- Read the verdict from `result.status`:
  - `VALID`: the official register confirms the number. Mention the registered name when one is returned.
  - `INVALID`: the number is wrong or not registered.
  - `UNVERIFIED`: the format is correct, but no register could confirm it.
  - `INDETERMINATE`: the register did not answer. Suggest trying again later. Never call this invalid.
  - `UNSUPPORTED`: LookupTax does not cover this country or number type.
- LookupTax validates business tax IDs only. Do not use it for personal identifiers such as social security or national ID numbers.
- For lists over 200, `batch_submit` starts an asynchronous job (Enterprise plans). Check it with `batch_status`.
