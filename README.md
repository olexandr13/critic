# critic

[![skills.sh](https://skills.sh/b/olexandr13/critic)](https://skills.sh/olexandr13/critic)

An agent skill for strict, honest critique of anything: code, a diff or PR, a design, an idea, a plan, a document. It lists only the real drawbacks, with evidence, ranked by severity.

> ⚠️ No praise, no strengths, only drawbacks. Skip it if blunt criticism would hurt more than help.

## Install

```bash
npx skills add olexandr13/critic
```

## Usage

Pass a file, URL or text, or nothing to criticise the last thing in the conversation. Plain-language requests work too.

```
/critic docs/plan.md
/critic https://example.com/landing
/critic
What could go wrong with my plan to sell snow?
```

## License

[MIT](LICENSE)
