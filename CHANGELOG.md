# Changelog

All notable changes to the Grasp plugin are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.15]

### Changed

- The `sizing-markets` and `competitive-mapping` skills read each phase's instructions from the files bundled with the skill, such as `scoping.md` and `output.md`, instead of loading them with `grasp_read_docs`.
- Skills no longer restrict the model's other tools. `sizing-markets` and `sourcing-event-rosters` drop their lines against web search. When a market report allowance or the workflow usage limit is reached, `sizing-markets`, `competitive-mapping` and `workflows` pass the message on and ask the user how to go on.
- README: the data-handling section lists the free-text context requests can carry, such as a contact column's `brief` and a market sizing's purpose and `user_anchors`. A new section lists which tools spend credits or allowances. People listed in contact data can ask Grasp for removal at privacy@grasp-ai.com. The feature list covers the tools added since 1.6.0.

## [1.6.14]

### Added

- `grasp_get_fund_profile` profiles a private equity or other investment firm: its funds, strategies, investment criteria, portfolio and team. The `company-lookup` skill routes investment-firm questions to it.

## [1.6.13]

### Changed

- Market sizings and competitive maps have their own page in Grasp and count toward a market report allowance. The `sizing-markets` and `competitive-mapping` skills tell the user when a tool refuses because the allowance is used.

## [1.6.12]

### Changed

- The `competitive-mapping` skill researches yes-or-no player attributes as Yes, No or Not found.

## [1.6.11]

### Added

- README: the data sources, legal basis and removal route for contact data.

## [1.6.10]

### Changed

- The market sizing page reads every section by country or by the chosen split.

## [1.6.9]

### Added

- MIT license and privacy policy link for the Claude plugin directory.

## [1.6.8]

### Changed

- The market growth search puts numbers on more of the trends it finds.

## [1.6.7]

### Changed

- The market sizing and competitive map pages are redesigned.

## [1.6.6]

### Added

- `grasp_collect_event_roster` collects one edition's roster of a conference, trade show or other event into a company table, with the new `sourcing-event-rosters` skill.

## [1.6.5]

### Added

- `grasp_get_valuation_comps` returns a private company's valuation comps: public peer groups, precedent transactions and the enterprise value ranges they imply.

## [1.6.4]

### Added

- Competitive maps: the `competitive-mapping` skill and `grasp_write_competitive_map_page` split a market into archetypes of players, place the key players on two axes and collect each archetype's trends and deals, on a page in Grasp. `sizing-markets` can run a sizing and a map together.

## [1.6.3]

### Changed

- Market sizing builds the top-down estimate piece by piece from the figures it reads, and the headline can blend it with the bottom-up.

## [1.6.2]

### Changed

- Market sizing splits the market by any axis the user names, such as product, customer segment or channel.

## [1.6.1]

### Added

- Market sizing: the `sizing-markets` skill and its tools size a market as a sourced low / base / high range, from the companies in it and published figures, on a page in Grasp.

## [1.6.0]

### Added

- Grasp projects. `grasp_list_projects` lists the projects the user belongs to. `grasp_get_project_memory` reads a project's memory, the team's brief for work in the project; it is changed only in the Grasp app. `grasp_list_project_tables` lists the project's saved lists and the tables in its shared chats; the table read and export tools read them read-only.
- `grasp_setup_conversation` accepts `project_id`, so the conversation and its tables are shared with the project's members.

### Changed

- The `creating-tables` skill checks a project's lists with `grasp_list_project_tables` before building one for the project.

## [1.5.0]

### Added

- `.codex-plugin/plugin.json`, `assets/` icons and `mcp.json`, so the same plugin can be submitted to the ChatGPT Plugin Directory. `mcp.json` declares the Grasp server as Streamable HTTP for ChatGPT; Claude keeps using `.mcp.json`. The manifest holds the listing details OpenAI requires: display name, descriptions, developer, category, capabilities, starter prompts, icons, and website, support, privacy and terms links.

### Changed

- Skills use provider-neutral wording: `screening-and-shortlisting` refers to the model's own knowledge instead of Claude's, and `creating-tables` calls Grasp tables "tables" instead of "table artifacts".

## [1.4.0]

### Added

- `grasp_create_table` accepts `geography.include_multinational_companies` for company tables. By default (`true`), a country or region scope includes multinational companies headquartered elsewhere that operate there. `false` keeps only companies headquartered in the scope.
- `grasp_get_table` and completed `grasp_check_job_status` results return `source_geography` for search tables: the countries, regions, and US states the table was created with and, for company tables scoped to countries or regions without US states, whether multinationals were included. The text summary names the same scope.

### Changed

- The `creating-tables` skill asks the user whether to include multinationals before creating a company table scoped to countries or regions, then passes the choice explicitly. The `company-lookup` skill lists an HQ-only scope as a possible reason a company is missing from a table, and both it and the `working-with-tables` skill point to `source_geography` to check the table's scope.

## [1.3.1]

### Changed

- Current ownership has one documented lifecycle on company and buyer tables: inspect the default deferred `ownership` or `buyer_ownership` output, narrow first when appropriate, populate it, check coverage, then filter or analyze. Buyer Ownership classifies the organization identified by `buyer_url`; transaction tables remain unsupported, and generic research is reserved for ownership questions outside the schema.

## [1.3.0]

### Added

- `grasp_run_table_outputs` populates missing cells in existing research, compute, or structured Ownership outputs across a table's captured current filtered view.

### Changed

- Current ownership has one documented company-table lifecycle: inspect the default deferred `ownership` output, narrow first when appropriate, populate it, check coverage, then filter or analyze. Structured Ownership is explicitly unsupported on buyer and transaction tables, and generic research is reserved for ownership questions outside the schema.

## [1.2.0]

### Added

- `grasp_search_companies` resolves a free-text name/domain query and/or an exact `org_number` (optional `countries` filter) into ranked candidate legal entities with `company_id`. It is a lexical identity search, not a company-list builder; lists and universes stay with `grasp_create_table`.
- `grasp_get_buyer_deals` fetches the complete deal history of one known buyer by `company_id`: paginated deal records (newest first) with target identity and financials, deal year/status/stake, deal size, enterprise value, implied equity value, and EV/Sales, EV/EBITDA, deal-size/Sales, and deal-size/EBITDA multiples with derivation types, plus a coverage summary. Deals carry no stable ids yet.

### Changed

- **Breaking**: `grasp_get_company` now accepts only a `company_id` (from `grasp_search_companies` or a table company-id column). The previous URL, name, and org-number lookup modes are removed; identity resolution is the search tool's job. Old-style calls fail schema validation with an error pointing at search.
- The `deals` section of the company profile now returns an acquisition-history summary (total deal count, latest deal year) and routes per-deal detail to `grasp_get_buyer_deals`.
- Deal-data routing in the skills: known-buyer deal history goes through `grasp_get_buyer_deals` (lookup, full recall); transaction tables are reserved for semantic transaction discovery by target type.
- The `company-lookup` skill teaches the new flow: search candidates, pick the correct legal entity, then fetch by `company_id`. Company ids are session-scoped and should be resolved fresh rather than cached.

## [1.1.5]

### Added

- New `grasp_setup_conversation` tool. Call it once per table-building scope and reuse the returned `conversation_id` for every table created in that scope, so related tables land in one Grasp conversation and stay composable.

### Changed

- **Breaking:** `grasp_create_table`, `grasp_import_table`, and `grasp_compose_table` now require `conversation_id`. Calls without it are rejected.
- **Breaking:** table tools now require UUID `table_id` handles. Slugs are display, navigation, and SQL identifiers only and are rejected as tool handles.
- `grasp_compose_table` source tables must belong to the supplied `conversation_id` and have finished building. Tables from different conversations must be recreated under one setup conversation before composing.
- Status, list, and get tools now return `conversation_id` so existing table handles can be recovered.

## [1.1.1]

### Changed

- Updated repository references and install instructions to `grasp-ai/grasp-mcp-plugin`.

## [1.1.0]

### Changed

- Connect directly to the Grasp MCP server over HTTP (`https://app.grasp-ai.com/mcp`) instead of bundling a local stdio proxy.
- Slimmed the repository to a standard Claude plugin: skills, manifest, and `.mcp.json` only.

### Removed

- Local MCP proxy (`mcp-server/`) and its launch scripts.
- Non-Claude host packaging (Codex, Cowork) and dev/test tooling (smoke scripts, evals, examples).
