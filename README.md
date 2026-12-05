<p align="center"><img src="assets/logo.png" alt="PULSE by DataDyne MCP" width="96"></p>

# PULSE by DataDyne MCP

Connect **Claude** or **ChatGPT** to your **Tekmetric** or **Shop-Ware** auto repair shop. Ask how the shop is doing today, pull any KPI for any period, find repair orders that lost money, and look up customers, vehicles and appointments, in plain English.

- **Server URL:** `https://mcp.datadyne.dev/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 with dynamic client registration. No API keys to paste.
- **Read-only:** 19 tools. Nothing in your shop system can be created, changed or deleted.
- **Hosted:** nothing to install at the shop.
- **Official MCP Registry:** `io.github.datadynedev/pulse-mcp`

[![PULSE by DataDyne MCP connector](https://glama.ai/mcp/connectors/io.github.datadynedev/pulse-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.datadynedev/pulse-mcp)

> This repository holds the public documentation and registry metadata for the hosted PULSE by DataDyne MCP server. The server itself is operated by DataDyne Technologies.

## Get access

PULSE by DataDyne MCP works with shops on Tekmetric or Shop-Ware that are connected to PULSE.

1. **Let's Talk Shop** at [datadyne.dev/lets-talk-shop](https://www.datadyne.dev/lets-talk-shop/) and pick Claude, ChatGPT or both. We set up your PULSE account and connect your shop.
2. **Sign in** at [pulse.datadyne.dev](https://pulse.datadyne.dev/) once your subscription is active.
3. **Connect your assistant** (below).

## Connect Claude

Open [PULSE by DataDyne MCP in Claude's connector directory](https://claude.ai/directory/pulse-datadyne) and click **Connect**. Sign in to PULSE, pick your shops and click **Allow**.

If your Claude organization only allows its own connectors, add a custom connector instead: **Settings, Connectors, Add custom connector**, URL `https://mcp.datadyne.dev/mcp`.

Requires a paid Claude plan (Pro, Max, Team or Enterprise).

## Connect ChatGPT

1. In ChatGPT open **Plugins** in the sidebar, click **Add**, then **Add custom MCP server**.
2. Name: `PULSE by DataDyne MCP`. Connection: **Server URL** `https://mcp.datadyne.dev/mcp`. Authentication: **OAuth**.
3. Tick **I understand and want to continue** and click **Create as a plugin**. Sign in to PULSE, pick your shops and click **Allow**.
4. In a chat, click **+** and pick PULSE by DataDyne MCP.

Requires a paid ChatGPT plan (Plus, Pro, Business or Enterprise). On Business or Enterprise a workspace admin may need to allow custom MCP servers.

## Other MCP clients

Any client that supports remote MCP servers with OAuth can connect to `https://mcp.datadyne.dev/mcp`. For example:

```json
{
  "mcpServers": {
    "pulse-datadyne": {
      "url": "https://mcp.datadyne.dev/mcp"
    }
  }
}
```

## What you can ask

- "How is my shop doing today compared with this week and this month?"
- "What were my car count, ARO and close ratio last month?"
- "Which invoices this month lost money?"
- "What repair orders are open in the shop right now?"
- "What appointments do we have this week?"
- "Find the customer with phone number ending 4821 and show their vehicles."

## Saved prompts

One-click routines in your assistant's prompt menu. Each one just runs the read-only tools below in the right order.

| Prompt | What you get |
| --- | --- |
| Morning huddle | Yesterday's numbers, month to date, what's in the bays and today's appointments, with talking points |
| End of day wrap-up | Today's sales, car count and ARO, invoices that lost money today, and what carries over |
| Weekly KPI review | This week against last week, with the biggest moves |
| Month-end review | KPIs against the prior month, the worst invoices, and wins, problems and actions |
| Find money leaks | Invoices under a margin floor, worst first, and the pattern behind them |
| What's in the shop | Every open repair order grouped by status, with anything that looks stuck |
| Customer lookup | Find a customer by name, phone or email and show their vehicles |

## Tools

All tools are read-only. Pass `shop_name` when a connection covers more than one shop.

| Tool | What it does |
| --- | --- |
| `refresh_session` | Start here: connected shops and providers, KPI names, date presets, last repair order update and open RO counts |
| `get_shop_summary` | How is my shop doing today: sales, gross profit, GP %, car count, ARO for today, this week and this month, plus open ROs |
| `compute_kpi` | One KPI (close ratio, car count, ARO, total sales, sold GP, sold hours and more) for a preset or date range |
| `compute_kpis` | Several KPIs in one call for the same period |
| `list_repair_orders` | Repair orders in a date range with customer, vehicle, advisor, status and totals |
| `get_repair_order` | Full detail of one RO: services, jobs, parts, labor, technician hours |
| `list_open_repair_orders` | Work in progress: vehicles in the bay, waiting on parts or estimate only |
| `list_negative_gp_ros` | Invoices that lost money or fell below a margin floor, worst first |
| `list_appointments` | Appointment book for a date range |
| `list_customers` | Customer directory, filterable by name or vehicle year, make and model |
| `search_customer` | Find a customer by name, phone or email (partial matches work) |
| `get_customer` | One customer: contact details and customer type |
| `list_vehicles_for_customer` | Every vehicle on file for a customer |
| `get_vehicle` | One vehicle: year, make, model, VIN, plate, engine |
| `list_employees` | Active service advisors and technicians |
| `list_data_sources` | Shops this connection can see |
| `list_kpis` | KPI names the shop's provider supports |
| `list_timelines` | Date presets the `timeline` parameter accepts |
| `list_tools` | Every tool on this connection |

## Privacy and security

- You choose which shops the assistant can see when you sign in, and can revoke access at any time in PULSE.
- KPI tools return totals only. Customer, vehicle, repair order and staff tools return the records you ask about. See Section 10 of the [Privacy Policy](https://www.datadyne.dev/privacy/).
- PULSE is made by DataDyne Technologies, an independent company. It is not made by Tekmetric or Shop-Ware. Shop-Ware here is the auto repair shop management system, not the Shopware e-commerce platform.

## Links

- Docs and setup: [datadyne.dev/mcp](https://www.datadyne.dev/mcp/)
- Guides: [Connect Tekmetric](https://www.datadyne.dev/connect/tekmetric/) and [Connect Shop-Ware](https://www.datadyne.dev/connect/shop-ware/) to Claude and ChatGPT
- Support: support@datadyne.dev
