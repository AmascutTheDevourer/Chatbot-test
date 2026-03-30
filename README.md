# IT Support Assistant Chatbot

A browser-based IT helpdesk chatbot built as a design exercise for eGain's Customer Service Chatbot Interaction Designer assignment. It guides users through technical troubleshooting for three common IT issue categories: network connectivity, slow performance, and account/login problems.

---

## Setup

No build step required. Open `it-chatbot.html` directly in any modern browser.

```bash
open it-chatbot.html        # macOS
start it-chatbot.html       # Windows
xdg-open it-chatbot.html    # Linux
```

---

## Screenshots

> _Type a message or click a quick-reply button to start a session. The bot will guide you through a diagnostic flow based on your issue category._

---

## Design Philosophy

### Guided flows, not open-ended conversation

Most IT chatbots try to parse free-form natural language and frequently fail in frustrating ways. This bot takes the opposite approach: it presents **quick-reply buttons at every step** so users always know what options are available, while still accepting typed input for users who prefer it. The goal is to eliminate dead ends — the most common failure mode of rule-based chatbots — by making every valid path visible.

### State machine over if-else spaghetti

The conversation logic is modelled as an explicit **finite state machine**: a `FLOWS` object maps each named state to a `bot()` function (what to say) and a `next()` function (where to go based on input). This separation makes the dialogue easy to reason about, extend, and debug. Adding a new issue category means adding one entry to `FLOWS`, not untangling nested conditionals.

### Terminal aesthetic as functional metaphor

The visual design — dark background, monospace type, grid overlay, code blocks with `$` prompts — isn't just cosmetic. It sets a tone that says _"this is a tool, not a toy."_ IT users are comfortable in terminals. Framing the bot in that language builds trust that the advice it gives is technically grounded. Color-coded status tags (`WARN`, `OK`, `INFO`) borrow the visual grammar of log output, making the severity of each message immediately legible.

### Show the commands, not just the outcome

Where most support bots say "restart your network adapter," this bot surfaces the **actual terminal commands** inline in code blocks. This serves two audiences: less technical users can copy-paste exactly what they need, while experienced users can verify the advice is sound before running anything. Transparency in the steps builds confidence in the tool.

### Graceful escalation as a first-class state

Escalation isn't a fallback — it's a designed destination. When the bot can't resolve an issue, it generates a ticket ID, sets a response time expectation, and tells the user exactly what happens next. This mirrors how good human support works: even when you can't fix something immediately, acknowledging the problem and setting clear expectations is itself valuable.

### Error handling through routing, not error messages

Rather than displaying generic "I didn't understand that" messages, unrecognised inputs are routed to `STATE.ESCALATE` — which treats them as genuinely unresolved issues and hands them to a human. This means the bot never appears broken; it just acknowledges its limits and passes the baton appropriately.

---

## What I'd Improve With More Time

- **NLP intent detection** — replace keyword matching in `next()` functions with a small intent classifier so the bot handles paraphrased inputs more gracefully (e.g. "it's still not working" → escalate, regardless of phrasing).
- **Session persistence** — store conversation history in `localStorage` so users can resume a session after accidentally closing the tab.
- **Live agent handoff** — wire the escalation state to a real ticketing API (Jira, ServiceNow, Zendesk) so the generated ticket ID is real, not illustrative.
- **Feedback loop** — add a thumbs-up/down rating after each resolution so the bot's effectiveness can be measured and flows can be refined over time.
- **Accessibility** — add ARIA live regions so screen readers announce bot messages as they arrive.

---

## Technical Notes

The chatbot is a single self-contained HTML file with no external dependencies beyond Google Fonts. All logic is vanilla JavaScript. The state machine pattern means any state can be unit-tested in isolation by calling `FLOWS[stateName].next(input)` directly in the browser console.

```js
// Example: test that "ping timed out" routes to NETWORK_PING
FLOWS['network'].next('request timed out') // → 'network_ping'
```
