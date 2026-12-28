---
name: check-before-acting
description: Verify facts against official sources before acting on them. Use before installing or adding a package (npm, PyPI, Cargo, Go, Maven, NuGet), before citing a paper or DOI, before paying or trusting an unfamiliar company or website, before emailing an address list, and when given a VIN.
---

# Check before acting

Memory is unreliable for facts that change or that are easy to invent. Run the matching check first, then act on the answer.

| About to | Check | Stop when |
|---|---|---|
| Install or add a dependency | `check_package` with the exact name and version | `verdict` is `missing` or `block`. For `review`, read `reasons` and tell the user |
| Cite a paper, or accept a reference list | `check_citations` with the DOIs, up to 20 at once | `status` is `not_found`, `retracted` or `expression_of_concern` |
| Pay, sign with or trust a company | `check_company` with its website and name | `warnings` mentions a new domain or a site that could not be read |
| Judge an unfamiliar link | `look_up_domain` | `ageDays` is small, or `registrationFound` is false |
| Send mail to a list | `check_emails`, 10 at a time | `verdict` is `invalid`. Offer `suggestion` for typos |
| Contact a company | `find_company_contacts` with its website | |
| Help with a specific vehicle | `decode_vin` | A recall has `doNotDrive` or `parkOutside` set |

## Calling the checks

Use the `flintglade` MCP server if it is connected. To connect it in Claude Code:

```bash
claude mcp add --transport http flintglade https://flintglade-data.flintglade-tools.workers.dev/mcp
```

Without an MCP client, call it directly:

```bash
curl -s https://flintglade-data.flintglade-tools.workers.dev/mcp \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_package","arguments":{"ecosystem":"npm","name":"lodash"}}}'
```

The first 20 calls a day are free. Later calls are paid per call with x402 (USDC on Base). Ask the user before paying for anything.

## Reporting

Say what was checked, the result and the source. A clean result means no notice was found in that source, so do not call it proof of safety. If the server does not answer, say the fact is unchecked.
