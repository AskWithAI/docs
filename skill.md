---
name: askwithai
description: Build, integrate, test, and operate AskWithAI Decision Runtimes using @askwithai/sdk, the askwithai CLI, the Decision API, and the AskWithAI MCP server. Use when adding AskWithAI decision routing to an app or agent, defining questions and mistake costs, switching serving modes (parity, shadow, active), reporting real outcomes, or reading receipts.
license: MIT
compatibility: Node.js 22+ for @askwithai/sdk and the askwithai CLI. Works with any HTTP client via the Decision API.
metadata:
  author: AskWithAI
  website: https://docs.askwith.ai
---

# AskWithAI — Decision Runtime Platform

AskWithAI helps agents and applications make repeated decisions that are accurate, fast, and always improving. Each **Decision Runtime** pairs a fast, calibrated decision model with a plain-code **control plane** that escalates to a reasoning model, a council of diverse models, or human **Expert Review** only when the expected cost of a mistake is higher than the cost of a second opinion.

The fast model makes **System 1** judgments: quick, intuitive answers to small questions, with an honest probability for each. Plain code turns those judgments into a decision, and escalates to **System 2** — slower, deliberate reasoning — only when a mistake would cost more than asking.

## Core concepts

- **Decision Runtime**: One repeated decision (for example, `acme/payment-refund`) with its questions, rules, mistake costs, models, versions, and history.
- **Question types**: yes/no labels, `pick_one` choices (optionally `optionsFrom` per request), and numbered `score` scales.
- **Decision API**: `POST /v1/decide/{owner}/{runtime}` returns typed answers and a plain-language **receipt** (who answered, why, time, and cost).
- **Control plane**: Plain code, never a model, that compares expected mistake cost (`chance of being wrong × mistake cost`) against the price of a second opinion.
- **Stages**: Overview, Expert Review, Design, Test, Deploy, Improve.
- **Serving modes**: Adopt safely in three steps:
  - `parity`: callers get the fast model's own answer, and every call is recorded with a receipt.
  - `shadow`: callers still get the parity answer, and full routing also runs in the background so the two can be compared.
  - `active`: callers get the routed answer.
- **Outcomes**: Report what really happened with `POST /v1/decisions/{id}/outcome` or `client.reportOutcome(...)`, so future versions learn from real results and pass release checks before going live.
- **Data labels**: `SIMULATED`, `RECORDED`, and `LIVE`. Only `LIVE` data counts in statistics.

## Install and call with `@askwithai/sdk`

```bash
pnpm add @askwithai/sdk
```

```ts
import { AskWithAI, createDecision, formatReceipt } from "@askwithai/sdk";
import { z } from "zod";

const askwithai = new AskWithAI({
  apiKey: process.env.ASKWITHAI_API_KEY!,
});

const checkRefund = createDecision(askwithai, {
  runtime: "acme/payment-refund",
  schema: z.object({ approve_refund: z.enum(["approve", "deny"]) }),
});

await checkRefund.verify(); // fail fast if the live labels differ

const { answers, final, decision } = await checkRefund(
  {
    order_id: "ord-10",
    amount: 240,
    item: "27-inch 4K monitor",
    days_since_purchase: 34,
    reason: "Factory defect under 1-year warranty.",
  },
  { idempotencyKey: "ord-10" }
);

if (final) console.log(answers.approve_refund);
console.log(formatReceipt(decision).join("\n"));
```

`final` is false when a person or a missing fact is still pending. A call waits up to 25 seconds for a running decision; set `waitForMs` to change that.

## Common CLI workflows (`askwithai`)

```bash
npx askwithai init
npx askwithai endpoints --grep batch        # any endpoint, read from the live API description
npx askwithai push ./payment-refund --runtime acme/payment-refund
npx askwithai check ./payment-refund --runtime acme/payment-refund
npx askwithai mode acme/payment-refund shadow
npx askwithai mode acme/payment-refund active
npx askwithai decide acme/payment-refund --input '{"order_id":"ord-10","amount":240}'
npx askwithai status acme/payment-refund
npx askwithai outcome <decisionId> --labels '{"approve_refund":"approve"}'
npx askwithai replay --runtime acme/payment-refund --version 2 --against live
npx askwithai review list acme/payment-refund
npx askwithai skill add acme/payment-refund   # typed MCP config + SKILL.md for this runtime
```

Add `--json` for raw output. Exit codes: `0` success, `1` a failed check or API error, `2` bad usage or a missing key.

## Decision API (HTTP — SDK is optional)

The TypeScript SDK is completely optional. Any app or agent can call AskWithAI directly with plain `fetch` (or any HTTP client):

- **Drop-in from Jev (System One) with zero SDK:** keep your existing `fetch` body and change only the URL and key:

```ts
// Before (Jev over plain HTTP):
// const url = "https://api.typesafe.ai/v1/systemone";
// const key = process.env.TYPESAFE_API_KEY!;

// After (AskWithAI drop-in, no SDK):
const url = "https://api.askwith.ai/v1/runtimes/acme/payment-refund/v1/systemone";
const key = process.env.ASKWITHAI_API_KEY!;

const res = await fetch(url, {
  method: "POST",
  headers: { Authorization: `Bearer ${key}`, "Content-Type": "application/json" },
  body: JSON.stringify({ state: { amount: 240, days_since_purchase: 34 }, questions: [{ key: "approve_refund", type: "binary" }] }),
});
const decisionId = res.headers.get("askwithai-decision-id");
const data = await res.json();
```

- **Native Decision API (supports person review & receipts):** `POST https://api.askwith.ai/v1/decide/{owner}/{runtime}` with `Authorization: Bearer $ASKWITHAI_API_KEY` and JSON body `{"input": {...}}`.
- **Batch:** `POST https://api.askwith.ai/v1/decide/{owner}/{runtime}/batch` with up to 1,000 items and a shared `maxBudgetUsd`.
- **Outcomes & missing facts:** `POST https://api.askwith.ai/v1/decisions/{id}/outcome` (`{"labels": {...}}`), `POST https://api.askwith.ai/v1/decisions/{id}/input`.
- **Status codes & webhooks:** `200` means finished; `202` means running, waiting for a person, waiting for a fact, or paused. Signed webhooks cover `decision.finalized`, `decision.input_required`, `review.settled`, `review.expired`, and `review.council_ready` (when a pre-warmed MeetWithAI council is ready).

## MCP for coding agents and agent scripts

- **Typed runtime endpoint:** `POST https://api.askwith.ai/api/mcp/{owner}/{runtime}` gives pre-bound `decide` and `decide_batch` tools with exact schemas compiled from that runtime.
- **Workspace endpoint:** `POST https://api.askwith.ai/api/mcp` gives all 18 tools, each with `outputSchema` and `structuredContent`. Add `?typedTools=1` for typed `decide_<slug>` and `decide_batch_<slug>` tools across up to 25 active runtimes.
- Tools cover deciding, batch screening, reading results, Expert Review, outcomes, versions, release checks, and stress tests.
- `npx skills add https://docs.askwith.ai` installs the general AskWithAI skills. `GET /SKILL.md` is a setup skill; `GET /llms.txt` describes the API for agents.

## Constraints and best practices

- Never ask a model whether to escalate; routing and release checks are always plain code.
- Only a person's ruling or a real outcome may become a test label. Model disagreement is a lead, not a label.
- Keep `ASKWITHAI_API_KEY` on the server; never expose it in client-side browser code or commit it to Git.
- Start in `parity` or `shadow` before switching a production runtime to `active`.
- A request may narrow the serving mode, never widen it.
- Never auto-settle `pending_review` items from a script; return them to a person or leave them in Expert Review.
- Report outcomes after the fact so the runtime stays calibrated against reality.
