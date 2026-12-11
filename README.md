# Grasp Plugin

> Public source warning: everything in this directory is published to the public
> `grasp-ai/grasp-mcp-plugin` repository after merge to `main`. Do not include
> secrets, private endpoints, customer data, internal implementation details, or
> unreleased IP unless it is intentionally public.

A Claude plugin for Grasp-powered M&A and deal work. It connects Claude to the
hosted Grasp MCP server so agents can source companies, build and enrich tables,
screen and shortlist targets, find buyers, and pull contacts through natural
language — backed by Grasp's company, financial, ownership, and contact data.

## Features

- **Sourcing** — build company, buyer, and transaction universes from a business
  activity, geography, and size filters, or import a CSV/Excel list. Imported
  rows match best by URL/domain; organization number plus country and name plus
  country/location are also supported.
- **Screening & shortlisting** — turn long lists into qualified, ranked, top-N
  shortlists with coverage checks and transparent escalation.
- **Saved workflows** — reuse your organization's table methods on a new list,
  stage by stage, and save or update your own.
- **Enrichment** — add financials, headcount, ownership, research, and computed
  columns to existing tables.
- **Company intelligence** — resolve a name, domain, or org number to the right
  legal entity, then profile it (business, financials, ownership, employees,
  LinkedIn, acquisition-history summary, similar companies).
- **Buyer deal history** — pull the complete recorded deal history of a known
  buyer, including deal values and valuation multiples with derivation types.
- **Valuation comps** — get a private company's public peer groups and
  precedent transactions with their multiples, and the enterprise value ranges
  they imply.
- **Investment firms** — profile a private equity or other investment firm: its
  funds, strategies, criteria, portfolio and team.
- **Market sizing** — size a market as a sourced low / base / high range, built
  from the companies in it and checked against published figures, on a page you
  can share.
- **Competitive maps** — split a market into types of players, place the key
  players on two axes, and collect the trends and deals behind each type.
- **Event rosters** — collect a conference or trade show's exhibitors, sponsors
  and speakers into a table.
- **Monitors** — watch companies or a table for events such as acquisitions,
  leadership changes, funding rounds and new annual accounts.
- **Contacts** — find person-level outreach contacts (CEO/owner/founder, corp
  dev, M&A) for selected companies or buyers.
- **Table work** — filter, sort, query (SQL), describe, and export tables.
- **Projects** — work inside a Grasp project: apply its project memory, build
  tables the project's members can see, and read the lists the team saved.

## Prerequisites

- Claude Code CLI, Claude Desktop, or claude.ai.
- A Grasp account with an active subscription and MCP entitlement for your
  organization. Tool access is scoped to that entitlement.
- Network access to `https://app.grasp-ai.com/mcp`.

## Installation

Add this repository as a plugin marketplace, then install:

```text
/plugin marketplace add grasp-ai/grasp-mcp-plugin
/plugin install grasp@grasp-plugins
```

The plugin ships `defaultEnabled: false`, so enable it for your project via
`/plugin`, then run `/reload-plugins`.

It bundles a single MCP server (`grasp`) configured in `.mcp.json` to connect
over HTTP to the hosted Grasp endpoint:

```json
{
  "mcpServers": {
    "grasp": {
      "type": "http",
      "url": "https://app.grasp-ai.com/mcp",
      "alwaysLoad": true
    }
  }
}
```

## Authentication

You authenticate with your Grasp account on first connect. No API key is stored
in the plugin, and access is scoped to your organization's Grasp entitlements and
subscription.

## Usage Examples

See [`examples/`](./examples) for full walkthroughs. A few prompts to start:

These examples are intentionally lightweight so they can double as quick
workflow validation prompts during plugin updates.

```text
Build a list of Nordic pest control providers for Anticimex, 10–75 employees,
specializing in rodent control, then shortlist the 10 best targets.
```
```text
Find likely acquirers for a UK industrial MRO distributor doing ~£40M revenue.
```
```text
Pull the full Grasp profile for stripe.com and build a table of 15 similar companies.
```

## Permissions & data handling

- The `grasp` server exposes both **read** tools (lookup, list, query, describe,
  export) and **write** tools (create/update/import/compose tables, add research
  columns, start monitors, save workflows, write report pages). Write tools
  modify your Grasp workspace.
- Requests carry what Claude passes to the Grasp tools for your request:
  - company names, domains, organization numbers and filters;
  - rows you explicitly pass to an import tool;
  - research questions and other descriptions of what to find, such as what to
    keep from an event roster or what a growth search should focus on;
  - context about your deal or project, in free-text fields. A contact
    column's `brief` holds the outreach goal, the decision wanted and known
    context, such as a target's sector, geography and scale. A market sizing's
    scope holds its purpose and, in `user_anchors`, figures you already hold,
    such as a client's revenue or a market size from your own report;
    corrections you give later carry their figure and source the same way;
  - the wording Claude writes for market sizing and competitive map pages, and
    a saved workflow's description and instructions;
  - with each call, a short summary of your goal (`usage_rationale`), which
    Grasp logs.
- Grasp stores what these tools save, such as tables, research, report pages,
  monitors and workflows, in your organization's Grasp workspace. Leave out
  details you don't want stored in Grasp, or tell Claude to.
- The plugin has no access of its own to your Claude chat history, memory or
  files. A detail from your chat or an uploaded file reaches Grasp only when
  Claude puts it in a tool call, as above. CSV/Excel files are parsed by the
  client/agent before calling the import tool.
- Data returned by Grasp is processed under the Grasp privacy policy:
  https://www.grasp-ai.com/privacy-policy

## Usage and costs

Some tools spend your organization's Grasp credits or allowances, as your plan
sets them. Claude says so before it starts a monitor, a market sizing, a
competitive map or a saved workflow's research, and asks before unlocking
contact details:

- Research columns, including those a market sizing, competitive map or saved
  workflow adds, spend research credits per row researched.
- Unlocking contact details spends unlock credits.
- A monitor bills credits for every check until it is stopped.
- Market sizings and competitive maps count toward the organization's market
  report allowance; applying a saved workflow counts toward its monthly workflow
  limit; rows returned by table queries count toward its annual row allowance.

## Contact data and privacy

`grasp_search_contacts`, `grasp_unlock_contact_emails`, contact columns and
company profiles from `grasp_get_company` return named people's professional
contact details: name, job title, employer, work email, phone number and
LinkedIn profile.

- **Data sources:** Apollo.io (ZenLeads, Inc.) and public web pages, such as
  company websites and press releases.
- **Legal basis:** Grasp Research AB processes these professional details on
  the basis of its own and its customers' legitimate interests in
  business-to-business research and business development (Article 6(1)(f)
  GDPR).
- **Removal:** if you are listed and want to be removed, email Grasp at
  privacy@grasp-ai.com. Grasp suppresses your details and forwards the request
  to Apollo. You can also ask Apollo directly through its Privacy Center:
  https://www.apollo.io/company/privacy-center

## Notes & limitations

- This configuration connects to Grasp's hosted MCP server; there is no local
  server to install or run.
- Table creation, updates, and research run as **async jobs**; the skills poll
  job status automatically.
- Previews returned by read tools are samples — full-table, top-N, and coverage
  claims are backed by row, query, describe, or export results.

## Questions or issues?

Contact Grasp support at https://www.grasp-ai.com/contact, email privacy
questions to privacy@grasp-ai.com, or open an issue in this repository.

## License

[MIT](./LICENSE). The Grasp name and logos, including the files in `assets/`, are
trademarks of Grasp Research AB and are not covered by this license.
