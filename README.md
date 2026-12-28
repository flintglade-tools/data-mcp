# Flintglade Data

An MCP server that checks facts against their official source: whether a package exists, whether a paper was retracted, who runs a company, how old a domain is.

Asking about `10.1016/S0140-6736(97)11096-0`, a 1998 paper in The Lancet, returns:

```
status:  retracted
notices: Correction 2004-03-06, Retraction 2010-02-06
         reasons: Falsification/Fabrication of Data, Investigation by Third Party, ...
```

## Connect

No install or account needed.

```
https://flintglade-data.flintglade-tools.workers.dev/mcp
```

Claude Code:

```bash
claude mcp add --transport http flintglade https://flintglade-data.flintglade-tools.workers.dev/mcp
```

Codex, in `~/.codex/config.toml`:

```toml
[mcp_servers.flintglade]
url = "https://flintglade-data.flintglade-tools.workers.dev/mcp"
```

Cursor, VS Code and other clients that take JSON:

```json
{ "mcpServers": { "flintglade": { "type": "http", "url": "https://flintglade-data.flintglade-tools.workers.dev/mcp" } } }
```

To test it, ask: "Is there an npm package called `lodahs`, and is it safe?"

## Tools

| Tool | What it answers | Source | Price per call |
|---|---|---|---|
| `check_package` | Does this package exist on npm, PyPI, Cargo, Go, Maven or NuGet? Known vulnerabilities, malware reports, license, latest version | deps.dev, OSV | $0.003 |
| `check_citations` | Do these DOIs exist, and was any paper retracted or corrected? Up to 20 at once | doi.org, Retraction Watch, Crossref | $0.005 |
| `check_company` | Who is this company? Domain age, contact details, legal entities, SEC filers, warnings | RDAP, DNS, GLEIF, SEC, its website | $0.03 |
| `find_company_contacts` | Emails, phones, address and social profiles from a company website | The website | $0.02 |
| `look_up_domain` | Registrar, age, expiry, name servers, mail provider, SPF and DMARC | RDAP, DNS | $0.004 |
| `check_emails` | Typos, dead domains, disposable and shared addresses. Up to 10 at once | DNS | $0.004 |
| `decode_vin` | Vehicle details and US safety recalls | NHTSA | $0.005 |
| `get_weather` | Weather now and the forecast for the days ahead, for a town or city | MET Norway, GeoNames | $0.002 |
| `geocode_address` | Coordinates of a town, landmark or street address. Streets in the US, France, the Netherlands, Norway and Switzerland, and UK postcodes | National address registers, GeoNames, Wikidata | $0.002 |
| `look_up_company` | A company's industry, size, founding year, city and description from its domain or name | Wikidata, its website | $0.01 |
| `read_document` | The text of a PDF, Word, Excel or similar file as Markdown | The file | $0.005 |
| `read_web_page` | The text of a web page as Markdown | The page | $0.002 |
| `translate_text` | Up to 20,000 characters into another language, with Markdown and links kept | Gemma 4 | $0.003 |
| `transcribe_audio` | What is said in a recording of up to 10 MB | Whisper large v3 turbo | $0.01 |
| `generate_image` | A picture from a description, in five shapes | FLUX.2 klein | $0.01 |
| `take_screenshot` | A web page as an image, first screen or whole page | The page | $0.004 |
| `find_funded_companies` | US companies that just raised money, with executives and phone | SEC Form D | $0.05 |
| `find_new_businesses` | Companies registered in the past days in CT, NY and CO | State registries | $0.05 |
| `find_contractors` | Licensed contractors, or a license check, in WA, OR and TX | State license records | $0.03 |
| `find_ucc_filings` | Businesses that just borrowed, or whose financing is about to lapse, in CT and CO | State UCC records | $0.05 |
| `find_building_violations` | Buildings with fresh code violations in New York, Chicago and New Orleans | City open data | $0.05 |
| `compare_prices` | Who sells a given x402 service, the cheapest call from each seller, and the price range | Sellers' x402 price notices | $0.01 |
| `price_history` | An x402 seller's prices now, and every change since December 28, 2026 | Sellers' x402 price notices | $0.01 |
| `find_register_news` | New lorry operators, food businesses and charities in the UK, US alcohol permits and mines, French shops just sold, new Norwegian companies | The official register | $0.05 |

Limits:

- `check_emails` tests the domain. It cannot tell whether a mailbox exists.
- `decode_vin` lists recalls for the model. It does not say whether one car was repaired.
- A clean result from `check_citations` means neither Retraction Watch nor the publisher has filed a notice. Titles and authors are missing for DOIs that Crossref does not hold, such as Zenodo records.
- `read_document` cannot read scans or some fillable forms.
- `translate_text`, `transcribe_audio`, `generate_image` and `take_screenshot` share a daily capacity. When it is used up they fail without charge until 00:00 UTC.
- Most small companies are not in the GLEIF register, so an empty result there is normal.

## Price

Twenty calls a day are free across `check_package`, `check_citations`, `check_company`, `find_company_contacts`, `look_up_domain`, `check_emails`, `decode_vin`, `compare_prices`, `price_history` and `find_register_news`. The other tools are paid from the first call.

The calling agent pays the price above in USDC on Base with [x402](https://www.x402.org). To pay by card, use [Glama](https://glama.ai/router/sellers/flintglade-data), [RapidAPI](https://rapidapi.com/flintglade/api/flintglade-data) or [MCPize](https://mcpize.com/mcp/flintglade-data). A call that fails is not charged.

The same tools work over plain HTTP, where every call is paid:

```bash
curl -i "https://flintglade-data.flintglade-tools.workers.dev/v1/package/check?ecosystem=npm&name=lodash"
```

Without a payment this returns `402 Payment Required` with the amount and address. An x402 client such as `@x402/fetch` pays and repeats the request. See [openapi.json](https://flintglade-data.flintglade-tools.workers.dev/openapi.json) and [llms.txt](https://flintglade-data.flintglade-tools.workers.dev/llms.txt).

For thousands of rows at once, use the matching Actors on [Apify](https://apify.com/flintglade).

## Privacy

Recorded for each call: the tool, whether it worked, how long it took, the country and the client name. Inputs and results are not stored. To answer a call, its input goes to the source named in the table. Models and the screenshot browser run on Cloudflare. Free calls are counted against a salted hash of the IP address that changes every day.

## Skill

[`skills/check-before-acting`](skills/check-before-acting/SKILL.md) tells an agent when to run each check, for example before `npm install` or before citing a paper.

## Help

Open an issue, or write to support@flintglade.com. The documentation and skill are under the MIT License. The hosted service's source is not included.
