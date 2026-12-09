# Agentic fraud ops: a sales-engineering work sample

A one-page interactive demo I built for my application to the **Senior Sales Engineer, MENA** role at Sardine. It shows how I'd run a first technical meeting with a Gulf BNPL and wallet prospect, using Tabby as the example because its fraud challenges are well documented in public sources.

**Live demo:** https://abraham-demos.github.io/sardine

## What's in it

- **Live investigation.** Pick one of three scenarios (cross-product layering, wallet account takeover, merchant collusion) and replay a five-agent investigation. A connections graph builds as each agent finishes, and every node can be clicked for its record.
- **Coverage map.** Public facts about the prospect, each linked to its source, with platform capabilities mapped to each of its three licences: BNPL, wallet and transfers.
- **Rule assistant.** A plain-language rule turns into rule logic and a simulated backtest, then goes to shadow mode, approval or rejection, with each action logged.
- **Integration.** Where the decision layer sits in the customer journey, plus an illustrative API payload.
- **Business case.** A live ROI model with sliders, so the prospect's own numbers can go in during the call.
- **Pilot plan and discovery questions.** An 8-week pilot with pass or fail criteria, and the questions I'd ask in a first meeting.

## How it's built

A single static HTML file: vanilla JavaScript, inline SVG and a small force-directed graph layout, with no framework and no backend. It works on desktop and mobile, in light and dark mode.

## Notes

- This is an independent candidate work sample. It is not produced, reviewed or endorsed by Sardine or Tabby.
- Investigation scenarios, accounts and figures are hypothetical. Public facts about the prospect link to their sources.
- Product and agent names describe publicly listed capabilities. Rule flows and API fields show how I would position the product; they are not claims about its current behaviour or schema.

Built by Abraham.
