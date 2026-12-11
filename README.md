# Form 5500 Employee Benefit Plans MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-form-5500-benefit-plans/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-form-5500-benefit-plans) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-form-5500-benefit-plans%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-form-5500-benefit-plans&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-form-5500-benefit-plans)](https://www.npmjs.com/package/@mambalabsdev/mcp-form-5500-benefit-plans) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-form-5500-benefit-plans)](https://www.npmjs.com/package/@mambalabsdev/mcp-form-5500-benefit-plans) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-form-5500-benefit-plans)](https://github.com/mambalabsdev/mcp-form-5500-benefit-plans/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-form-5500-benefit-plans) <a href="https://serverdex.io/server/com-mambabuilt-mcp-form-5500-benefit-plans?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Form 5500 Benefit Plans: listed on Serverdex" width="123" height="40" loading="lazy"></a>

An MCP server for the Mamba Labs Form 5500 Employee Benefit Plans actor on Apify. Form 5500 benefit plan filings by employer, EIN, or state.

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Give employer names, EINs, or states and the plan years you want. The actor downloads the U.S. Department of Labor Form 5500 datasets for each year, keeps the filings that match, and joins the insurers, brokers, service providers, and assets from the schedule files. It returns one row per plan filing, largest plans first, with two computed ratios: net assets per participant and the broker commission rate as a percent of premiums.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-form-5500-benefit-plans": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-form-5500-benefit-plans"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `find_form_5500_benefit_plans` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Which insurers and brokers does Starbucks use for its health plan?"
- "List 401(k) plans in Colorado with more than 500 participants."
- "Who is the recordkeeper on the Acme Inc 401(k) plan?"

## Tool

`find_form_5500_benefit_plans`. One tool. Example arguments:

```json
{
  "employers": [
    "Starbucks"
  ],
  "plan_years": [
    "2024"
  ]
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `employers` | array | no | Plan sponsor names, one per line, for example Starbucks or Acme, Inc. Matching is on whole words of the sponsor name or DBA name, so "Starbucks" matches "STARBUCKS CORPORATION". Company suffixes such as Inc, LLC, and Corp are ignored. Up to 200. |
| `eins` | array | no | Sponsor Employer Identification Numbers, 9 digits, with or without the dash. An EIN matches every plan the employer files. |
| `states` | array | no | Two letter U.S. state codes of the sponsor's mailing or location address. With employer names or EINs they narrow the match; on their own they return every plan in those states, largest first, up to max_results. |
| `plan_years` | array | no | Plan years to read, from 2019. Default: the year before last, the latest year DOL has mostly complete (filings are due up to 9.5 months after the plan year ends). Up to 5 years; each year is one dataset read. |
| `plan_kind` | string | no | any (default), pension (401(k), 403(b), profit sharing, defined benefit), or welfare (health, dental, vision, life, disability). |
| `min_participants` | number | no | Only plans with at least this many participants at the start of the plan year. Default 0. |
| `include_schedules` | boolean | no | yes (default): join Schedule A (insurers, insured persons, broker commissions and names), Schedule C (service providers and their pay), and Schedule H or I (assets and contributions) to each large plan filing. no: the Form 5500 fields only. |
| `include_small_plans` | boolean | no | no (default): large plans and small plans that file the full Form 5500. yes: also read the Form 5500-SF file, which most plans under 100 participants file. It is a second, larger dataset read per year, charged as small-plan-year-read. |
| `max_results` | number | no | The most filing rows this run returns, across all years, largest plans first. Default 100, up to 5000. |
| `max_charge_usd` | string | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `filing`, one plan filing | $0.005 | $0.00475 | $0.0045 | $0.00425 |
| `year-read`, one plan year of the Form 5500 dataset read | $0.03 | $0.0285 | $0.027 | $0.0255 |
| `small-plan-year-read`, one plan year of the Form 5500-SF dataset read (only with include_small_plans) | $0.08 | $0.076 | $0.072 | $0.068 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

A plan year DOL has not published, a refused download, a charge limit, and refused input are free rows. A plan year read is charged once even when no filing matches. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/form-5500-benefit-plans](https://apify.com/mambalabs/form-5500-benefit-plans)

## License

MIT. See [LICENSE](LICENSE).
