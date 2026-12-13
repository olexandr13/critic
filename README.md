# critic

[![skills.sh](https://skills.sh/b/olexandr13/critic)](https://skills.sh/olexandr13/critic)

An agent skill for strict, honest critique of anything: code, a diff or PR, a design, an idea, a plan, a document. It lists only the real drawbacks, each with evidence, ranked by severity.

> ⚠️ It gives no praise and lists no strengths, only drawbacks. Skip it if blunt criticism would hurt more than help.

## Install

```bash
npx skills add olexandr13/critic
```

Requires Node.js (for `npx`). Works with agents that support Agent Skills (`SKILL.md`), such as Claude Code.

## Usage

Give it a target: a file, a path, a URL or plain text.

```
/critic docs/plan.md
/critic https://example.com/landing
/critic I want to start a business selling snow
```

With no target, it criticises the last thing in the conversation (code, a diff, a plan, text, a design), including the agent's own work:

```
/critic
```

Or just ask in plain language. The skill triggers when you ask to criticise something, poke holes in it or find its drawbacks:

```
What are the drawbacks of my migration plan in docs/plan.md?
I want to start a business selling snow. What could go wrong?
```

URL targets need an agent that can fetch web pages. In agents without slash commands, use the plain-language form.

## Output

A one-line verdict, then up to ~5 drawbacks, worst first. Each one says what is wrong, why it matters and how to fix it.

- 🔴 **Critical**: broken, wrong, unsafe, or defeats the purpose
- 🟠 **Major**: significant cost, risk, or quality problem
- 🟡 **Minor**: real but small

Example for `/critic I want to start a business selling snow`:

> #### Verdict
> The business sells a product that is free where people want it and melts where they don't.
>
> #### Drawbacks
> 1. 🔴 **No buyers where snow is free**
> Snow falls for free in exactly the places where people want it, so buyers exist only in warm places. Getting it there takes refrigerated freight for a product worth almost nothing per kilo. Name the buyer first (ski resorts, film sets, events) and price against renting a snow machine.
>
> 2. 🟠 **Stock melts**
> Stock loses value every hour it spends above 0 °C, so any delivery delay is a direct loss. Without cold storage at both ends, one late truck wipes out the margin on the order.
>
> 3. 🟡 **Supply is seasonal**
> Natural snow is available only a few months a year in most places, so revenue stops off-season. Plan for a snow machine or a second product.

If it finds nothing real, it says "No real drawbacks found." instead of inventing problems.

## License

[MIT](LICENSE)
