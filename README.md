# Roofr API integration and MCP server: connect Roofr to ChatGPT, Claude and any AI agent

**Roofr API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Roofr account.** Roofr has no public API, no official MCP server and no ChatGPT or Claude app; it offers limited Zapier workflows. Cotlet.dev connects your own signed-in Roofr account to any AI agent, so you ask in plain words and the AI builds proposals, moves jobs and follows up for you.

## What you can ask

> Find Roofr proposals customers viewed but did not sign this week and draft a follow-up to each.

> Which jobs have sat in one stage of my Roofr board for over 7 days?

> Which new leads this week still need a roof report?

> Put every signed proposal from this month in a sheet with customer, address and total.

> How many proposals did I send this month, and how many were signed or lost?

## What roofers ask their AI to do in Roofr

From roofers' posts on Reddit, Facebook groups, review sites and the Roofr help center (checked 25 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Follow up proposals | "Find proposals customers viewed but did not sign this week and draft a follow-up to each. Send after my OK." | Weekly |
| Unstick the board | "Which jobs have sat in one stage for over 7 days? Suggest the next step for each." | Weekly |
| Reports for new leads | "Which new leads this week still need a roof report? List the address and customer." | Daily |
| Proposal data to my CRM or sheet | "Put every signed proposal from this month in a sheet with customer, address and total." | Your own endpoint, called from Google Sheets |
| Chase unpaid invoices | "List unpaid invoices over 14 days and draft a reminder for each. Send nothing yet." | Weekly |
| Close rate | "How many proposals did I send this month, and how many were signed or lost?" | Monthly |

Your AI asks you before it sends, buys, replies or changes anything. Payments stay in your hands.

## Roofr API

Roofr has no public API, webhooks or MCP server for your account; it has a Zapier app with 8 triggers and 1 action (checked 25 Nov 2026). With Cotlet.dev you build your own Roofr API: show your AI agent a job once in your signed-in Roofr account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/roofr

Endpoints you can build in a few minutes (none of them exists until you build it):

- `stuck-jobs`: Customer, address, stage and days in that stage
- `open-proposals`: Job, total and whether the customer viewed it
- `unpaid-invoices`: Job, total and days overdue
- `estimator-leads`: Name, address and the estimate shown
- `signed-proposals`: Customer, address and total of each signed proposal
- `add-job-note`: A note saved on the job you name

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/stuck-jobs`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Roofr tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"roofr":{"command":"uvx","args":["roofr-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t roofr-mcp .
docker run -i --rm -e COTLET_API_KEY roofr-mcp
```

Tools: `roofr_guide`, `roofr_status`, `roofr_open`, `roofr_read`, `roofr_click`, `roofr_type`, `roofr_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install roofr-mcp        # or run it once: uvx roofr-mcp connect
roofr-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 roofr_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 roofr_agent.py status    # is Roofr ready in your Cotlet.dev account
python3 roofr_agent.py guide     # Roofr screens and sign-in link
python3 roofr_agent.py read      # open Roofr, read the page, close the browser
python3 roofr_agent.py tools     # list Cotlet.dev tools
python3 roofr_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Roofr

These are real jobs Roofr users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Roofr account.

### Proposals and follow-up

#### Can ChatGPT or Claude follow up my Roofr proposals for me?

Yes. Roofr's Zapier app only tells another app when a proposal is sent, viewed, signed or lost. With Cotlet, ChatGPT or Claude reads your signed-in Roofr account, finds proposals viewed but not signed and drafts a follow-up for each customer. Nothing is sent until you say yes.

Ask your agent: "Find Roofr proposals customers viewed but did not sign this week and draft a follow-up to each. Send nothing until I say yes."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint, then call it every Monday from n8n, Make or Zapier to get the list of open proposals.

#### Can ChatGPT or Claude work out my close rate in Roofr?

Yes. With Cotlet, your agent counts the proposals you sent this month in your signed-in Roofr account and how many were signed or lost, then gives you the close rate. Roofr has no export of proposals, so the agent reads the numbers from the proposal pages.

Ask your agent: "How many Roofr proposals did I send this month, and how many were signed or lost? Give me the close rate."

As an API endpoint: Yes. Save the monthly count as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script to fill a sales sheet.

### Job board

#### Can AI keep my Roofr job board moving and show which jobs are stuck?

Yes. Roofr's board automations move jobs on rules you set. With Cotlet, ChatGPT or Claude reads your signed-in Roofr board, lists jobs that sat in one stage for over 7 days and suggests the next step for each. Nothing changes until you say yes.

Ask your agent: "Which Roofr jobs have sat in one stage for over 7 days? Suggest the next step for each and move nothing yet."

As an API endpoint: Yes. Save the stuck-jobs check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to post the list to Slack.

### Leads and reports

#### Can ChatGPT or Claude check which new Roofr leads still need a roof report?

Yes. With Cotlet, your agent reads this week's new leads in your signed-in Roofr account and lists the ones with no measurement report yet, with address and customer. Ordering a report costs money, so Cotlet does not pay for it. You order it yourself.

Ask your agent: "Which new Roofr leads this week still need a roof report? List the address and customer. Do not order anything."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to email you the leads waiting for a report.

### Invoices and payments

#### Can ChatGPT or Claude chase my unpaid invoices in Roofr?

Yes. With Cotlet, ChatGPT or Claude lists the unpaid invoices in your signed-in Roofr account that are over 14 days old, with the job, total and days overdue, and drafts a reminder for each customer. Nothing is sent until you say yes.

Ask your agent: "List unpaid Roofr invoices over 14 days old and draft a short reminder for each customer. Send nothing yet."

As an API endpoint: Yes. Save the unpaid-invoice list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Data into sheets and CRM

#### Can I get my Roofr proposals and invoices into QuickBooks, a CRM or a spreadsheet without Zapier?

Yes. Roofr has no public API, and its Zapier app has 8 triggers and 1 action. With Cotlet, your agent reads signed proposals and invoices in your Roofr account and adds them as rows to your sheet, CRM or QuickBooks, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Put every signed Roofr proposal from this month in my Google Sheet with customer, address and total. Show me the rows first."

As an API endpoint: Yes. Save the signed-proposals read as an endpoint in Cotlet that returns customer, address and total, and call it weekly from Google Sheets, n8n or Make.

## Questions from Roofr users

**Does Roofr have an API?**

Roofr has no public API (checked 25 Nov 2026). Its Zapier app fires on leads, job stages and proposal events, and its pricing FAQ calls these "limited Zapier workflows". Cotlet.dev works in your own Roofr account, so your AI agent can read jobs and send proposals.

**How do I connect Roofr to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Roofr once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Roofr API key.

**Is there a way to use Claude with Roofr?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Roofr account.

**Is there a Roofr MCP server?**

Roofr has no official MCP server. Cotlet.dev is a hosted MCP server that works in Roofr for you, 24/7, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can I get Roofr data into QuickBooks or a spreadsheet without Zapier?**

Roofr has no public API (checked 25 Nov 2026). Your AI reads signed proposals and invoices in your Roofr account and puts them in a sheet, or you build an endpoint and call it from Google Sheets, n8n or Make.

**Can AI keep my Roofr board moving?**

Yes. It lists jobs stuck in one stage, suggests the next step and moves a job only after your OK.

## Find it on

- [Roofr on Cotlet.dev](https://cotlet.dev/integrations/mcp/roofr?utm_source=github&utm_medium=readme&utm_campaign=roofr&utm_content=find)
- [PyPI package roofr-mcp](https://pypi.org/project/roofr-mcp/)
- [Odel](https://odel.app/modules/cotlet/roofr)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/roofr/)
- [Step-by-step guide (PDF) on Internet Archive](https://archive.org/details/cotlet-connect-roofr-to-ai-agents-guide)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/roofr?utm_source=github&utm_medium=readme&utm_campaign=roofr

Start free: https://cotlet.dev/signup?app=roofr&utm_source=github&utm_medium=readme&utm_campaign=roofr
