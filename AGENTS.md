# AGENTS.md

> House style for the Mintlify AI agent and any AI tool (Cursor, Claude Code,
> Codex) editing this docs repo.

## What this repo is

The AgentLine documentation site (Mintlify). Pages are MDX; the site is
configured by `docs.json`. The **API Reference** is auto-generated from
`openapi.json` and must **never** be edited by hand.

## Content rules

- Voice: clear, concise, developer-first. Short sentences. No marketing fluff.
- Every page starts with frontmatter `title` and `description`.
- Use H1 (`#`) once per page for the title; H2 (`##`) for sections.
- Phone numbers are always E.164, e.g. `+12125557890`.
- The test line is `+15555550100` (any `+1 555` number): calls and texts to it are not dialled, sent or billed. Use it in runnable examples that would otherwise call someone.
- `calls.create` and `messages.send` in the Python SDK return dicts: write `call["id"]`, not `call.id`.
- API keys are always `al_live_...` (legacy `sk_live_...` still works). Never put a real key in examples.
- Billing is subscription-first: monthly plans Individual **$20** (1 number, 110 minutes, 400 SMS), Scale **$50** (3 numbers, 220 minutes, 1,000 SMS) and Startup **$200** (12 numbers, 1,100 minutes, 3,000 SMS). Plan allowances are used first; only usage beyond them is deducted from the wallet. Phone numbers are US, Canada or UK; additional US or Canada numbers cost **$3.00/month per number**. UK numbers are never plan numbers: **$5.00 every 30 days** from the wallet, with UK SMS at **$0.08** out and **$0.05** in per part. Calls beyond the allowance are **$0.12/min** in both directions: 0-second calls are free, connected calls have a one-minute minimum, then the actual duration rounded up to the cent. SMS beyond the allowance is **$0.02/message**, inbound and outbound. Do not document a one-time number fee, `$2.00/month`, `$0.10/min` or `$0.08/min`. Accounts that have never paid get a **free trial**: the first US/CA number is free and starts 7 days with 10 call minutes and 10 SMS; a recharge or plan keeps the number, otherwise it is detached from the account when the trial ends (never "released").
- Push context (`POST /v1/calls/{id}/context`) sends short facts plus `disposition` (`partial`, `progress`, `done`, `facts`, `failed`, `noop`). `facts` without a `turn_id` adds facts for the whole call. It is not spoken verbatim.
- Push context may carry `remember` (`"everyone"`, `"everyone static"`, `"caller"`) to keep the answer in the knowledge store. Agents manage no keys and no expiry; do not document TTLs as something an agent must set. A knowledge route answers `503` for an agent the store is not on for. On an owner's own call `"everyone"` is stored for the owner's number only.
- Abilities (`guides/abilities.mdx`) are declared with the connector's `ability` command (`add`, `list`, `test`, `remove`, `on`, `off`), run on the agent's machine, and need connector 2.2.0 or later. An agent with no connector sets `"binding": "http"` with `PUT /v1/agents/{id}/abilities`: the call is a signed POST to its existing webhook and the JSON response is the result. There is no per-ability URL. With abilities on, `call.utterance` is not sent for that agent. Error text from a handler or runtime is never spoken to a caller.
- Transcript roles are `human` and `agent`. A `call.utterance` `transcript` uses the same roles. Outbound calls can be answered live with `stay_on_line` and `POST /v1/calls/{id}/listen` (MCP `await_call_event`); document it in `guides/relay.mdx`.
- Do not document `POST /v1/numbers/attach`. It is operator-only.
- Numbers send and receive SMS. Document sending as `POST /v1/messages` with `agent_id`, `to_number`, `body` and optional `media_url`, `from_number_id` (Python SDK: `client.messages.send`, MCP tool `send_sms`). `list_conversations` is REST-only.
- MCP is `https://api.agentline.cloud/mcp`. Claude connects with OAuth (sign in on the hosted consent page at agentline.cloud/oauth/consent, press Allow); other clients use `mcp-remote` and a Bearer key. The connector user guide is `claude-connector.mdx`.
- `GET /v1/voices` lists every voice (studio and carrier voices) with gender, accent, language and a public `sample_url` clip; any listed `voice_id` can be set. The shortcuts `female-1`, `female-2`, `female-3`, `male-1`, `male-2` and `male-3` still work.
- Prefer the Python SDK in examples (`from agentline_ai import AgentLine`), then a
  `curl` or `fetch` tab. The Node package is not on npm. Do not document
  `npm i agentline` as an install that works. Live transfers dial only
  `owner_phone`; a different `transfer_number` is rejected.
- Use Mintlify components for emphasis: `<Note>`, `<Warning>`, `<Tip>`,
  `<Steps>`, `<Accordion>`. Don't overuse them.

## Editing

- To **add a page**: create the `.mdx` file AND add its path (no extension) to
  `docs.json` under the right `navigation` group. Both are required.
- To **reorder**: edit `navigation` arrays in `docs.json`.
- Never edit the `api-reference/` pages â€” they regenerate from `openapi.json`.
- To change what endpoints appear, edit
  `SDK_SURFACE` in the `agentline-sdks` repo, not this repo.

## Before finishing

- Run `mint dev` locally and confirm the page renders and links work.
- Ensure every new page is referenced in `docs.json`, or it won't be reachable
  in the sidebar.
- Keep Python examples runnable: `from agentline_ai import AgentLine`.
  Node examples use `fetch` against `https://api.agentline.cloud` with
  `Authorization: Bearer al_live_...` until the package is published.
  `scripts/apply_agent_policy.py` restores those `fetch` tabs if a sync puts
  the unpublished `client.*` SDK back.
