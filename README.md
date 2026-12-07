# LookupTax for Claude

Validate business tax IDs and VAT numbers against official government registers in 100+ countries,
from Claude Code, Claude Cowork and claude.ai. LookupTax checks registers such as EU VIES, HMRC and
the Australian Business Register, and returns a clear verdict with the registered business name
when the register provides one.

## What it adds

- The **LookupTax MCP server** (`https://api.lookuptax.com/mcp`) with tools to validate one tax ID,
  up to 200 at once, or larger lists as batch jobs (Enterprise plans).
- Two skills:
  - **validate-tax-ids**: checks the numbers you ask about and explains each verdict.
  - **check-vendor-list**: validates every tax ID in a CSV or spreadsheet export and writes the
    results to a new file.

## Install

In Claude Code:

```
/plugin install lookuptax --marketplace lookuptax/lookuptax-mcp
```

In claude.ai or Claude Desktop, add the **LookupTax** connector from the directory instead.

Then open `/mcp`, choose **lookuptax** and sign in with your LookupTax account.
[Create a free account](https://platform.lookuptax.com/auth?page=register) if you don't have one.

## Try it

- "Is the German VAT number DE129274202 valid?"
- "Check this Australian ABN and tell me who it is registered to: 50 169 561 394"
- "Check the VAT numbers in suppliers.csv and give me a cleaned copy"

## Credits and data

Each tax ID checked uses 1 credit from your LookupTax plan and appears in your LookupTax history.
Only the tax ID, its country and, if you give one, a business name are sent to LookupTax.
See the [privacy policy](https://lookuptax.com/privacy).

## Support

Email support@lookuptax.com or see [lookuptax.com/mcp](https://lookuptax.com/mcp).
