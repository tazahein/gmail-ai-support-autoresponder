# gmail-ai-support-autoresponder

An AI-powered customer-support auto-responder built in **n8n**. When an email lands on a dedicated support address, **Claude Sonnet 4.6** reads it and automatically sends a warm, professional acknowledgement reply — threaded into the original conversation.

> Project 6 of my **Project NOVA** n8n apprenticeship. Pattern: build → test → document → ship.

---

## What it does

1. A customer emails the support address (`you+support@gmail.com`).
2. A Gmail filter auto-applies a `support` label to that email.
3. n8n's **Gmail Trigger** fires on any email carrying that label (and ignores everything else in the inbox).
4. An **AI Agent (Claude Sonnet 4.6)** reads the message and writes an acknowledgement reply that confirms receipt, restates the issue, and promises a human follow-up within 24 hours — **without inventing any facts**.
5. The reply is **sent back into the same thread automatically**.

---

## Architecture

```
Gmail Trigger ──▶ AI Agent (Claude Sonnet 4.6) ──▶ Gmail: Reply
 (label: support)     writes acknowledgement          sends, threaded
```

---

## Nodes

| Node | Role | Key settings |
|---|---|---|
| **Gmail Trigger** | Listens for support mail | Event: Message Received · Poll: Every Minute · Simplify: **OFF** (needed for body text) · Filter: **Label = `support`** |
| **AI Agent** | Writes the reply | Model: Claude Sonnet 4.6 · System message defines the acknowledgement persona · Require Specific Output Format: **OFF** |
| **Gmail (Reply)** | Sends the threaded reply | Resource: Message · Operation: **Reply** · Message ID from trigger · Reply to Sender Only: **ON** · Append n8n attribution: **OFF** |

---

## Key concepts I learned

- **Listening on a label, not a person.** Used Gmail plus-addressing (`+support`) plus a Gmail filter to create a dedicated support queue, then filtered the trigger by that label — so the bot only answers genuine support mail and never touches the rest of the inbox.
- **Reading the trigger's real output shape first.** The sender address is nested at `from.value[0].address`, and the body lives in the `text` field (only present when **Simplify is OFF**). Fetching a test event up front revealed the exact field paths before mapping anything.
- **Draft-first, then auto-send.** Built and verified with Gmail **Create Draft** (human-in-the-loop, zero risk) before switching to a real send step — a safe way to wire AI to a live inbox.
- **The Reply operation threads automatically.** Gmail's *Create Draft* doesn't reliably set the `In-Reply-To` / `References` headers, so threaded drafts can break. The **Message → Reply** operation sets them for you, so replies nest perfectly. Going live was a one-node swap.
- **No parser needed.** Unlike the structured-output projects, the AI's output *is* the email body (plain text), so no Structured Output Parser — one less moving part.
- **A guardrail before going live.** Auto-send means real emails to real people, so the filter went in **before** publishing: a sender whitelist for safe testing, then a label gate for production.

---

## Prompts

**System message (AI Agent):**

```
You are a customer support assistant. You write warm, professional acknowledgement
replies to incoming customer emails.

Follow these rules exactly:
- Greet the customer by their first name if a name is provided; otherwise use "Hi there,".
- Thank them for reaching out and confirm we have received their message.
- Briefly restate their issue in one sentence so they know we understood it.
- NEVER invent facts, order statuses, account details, refunds, or specific promises —
  you do not have access to any of those systems.
- Reassure them that a member of our team will personally review their message and
  follow up within 24 hours.
- Keep the reply to 3–5 short sentences: friendly, calm, and professional.
- End with "Best regards," on one line and "The Support Team" on the next.
- Output ONLY the body text of the email reply. No subject line, no quotation marks,
  no explanation.
```

**User message (AI Agent):**

```
A customer wrote in to support. Here are the details:

Customer name: {{ $('Gmail Trigger').item.json.from.value[0].name }}
Subject: {{ $('Gmail Trigger').item.json.subject }}
Message:
{{ $('Gmail Trigger').item.json.text }}

Write a warm acknowledgement reply following your instructions.
```

---

## Setup (to replicate)

1. **Gmail filter + label** — Create a filter on `To: you+support@gmail.com` → apply a new label `support`, and tick *Never send it to Spam*.
2. **n8n credentials** — Gmail OAuth2 + Anthropic API key.
3. **Import** `workflow.json`.
4. **Gmail Trigger** — set credential, Simplify **OFF**, Filter → Label = `support`.
5. **AI Agent** — attach an Anthropic Chat Model (Claude Sonnet 4.6); paste the system + user messages above; Require Specific Output Format **OFF**.
6. **Gmail Reply node** — Resource: Message, Operation: Reply, Message ID = `{{ $('Gmail Trigger').item.json.id }}`, Message = `{{ $('AI Agent').item.json.output }}`, Reply to Sender Only **ON**, attribution **OFF**.
7. **Publish.**

---

## Safety / design notes

- **Human-in-the-loop first.** Drafts were used for the entire first build; auto-send was switched on only after verifying output quality.
- **Label gate.** Only mail sent to the support address is answered — the rest of the inbox is untouched.
- **No hallucinated facts.** The persona is explicitly instructed never to invent order statuses, refunds, or policies; it acknowledges and defers to a human.

---

## Possible improvements (v2 ideas)

- **FAQ-grounded replies** — give the AI a small knowledge base so it can actually answer common questions, not just acknowledge.
- **Sharper issue restating** — in testing, *"ship around Thailand with COD?"* was restated as *"worldwide shipping."* Tightening the prompt to mirror the customer's exact wording would help.
- **Mark-as-read / processed label** after replying, as belt-and-suspenders against reprocessing.
- **No-reply / auto-reply filtering** to skip automated senders if the label gate is ever widened.

---

**Stack:** n8n Cloud · Claude Sonnet 4.6 · Gmail API
