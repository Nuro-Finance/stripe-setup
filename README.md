<h1 align="center">Easy Stripe setup</h1>

<p align="center">
  <b>Get your app out of Stripe's test mode and taking real money this afternoon.<br>An agent skill for Claude Code, Codex, Cursor or any chat.</b>
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-blue"></a>
  <img alt="Works with Claude Code" src="https://img.shields.io/badge/Claude%20Code-skill-d97757">
  <img alt="Works with Codex and Cursor" src="https://img.shields.io/badge/Codex%20%26%20Cursor-AGENTS.md-black">
</p>

---

You built the thing. Stripe is still in the sandbox, and every guide assumes you have a company, a lawyer and a backend engineer. You don't need any of them.

This skill walks your agent through it with you:

- **No company needed.** A sole-proprietor Stripe account goes live in about 10 minutes, free. When an LLC or a Delaware C Corp is worth it, and what each costs.
- **The cheapest answers to every Stripe question.** Which boxes to untick, which add-ons cost 3.5% a payment, which fraud and tax settings are free.
- **Keys never ship in your app.** A small Cloudflare Worker relay (free at this size) holds the secret key. Checkout, the customer portal and signed webhooks, all set up through the API.
- **Upgrade prompts where your users hit the wall,** not banners.
- **A test purchase first,** then real money.

And the agent never types a card number, bank number or secret key. You paste keys into your own terminal.

## Use it

**Claude Code:** copy the skill into your project, then say "help me start taking payments".

```bash
npx degit Nuro-Finance/stripe-setup/.claude/skills/stripe-setup .claude/skills/stripe-setup
```

**Codex, Cursor and others:** clone this repo next to your project, or copy `AGENTS.md` and the `.claude/` folder in. `AGENTS.md` points at the skill.

**ChatGPT or any chat:** paste [`SKILL.md`](.claude/skills/stripe-setup/SKILL.md) at the start.

## What done looks like

- Your Stripe account says live, with payouts to your bank.
- A test purchase turned the plan on and a cancel turned it off.
- You know the two things left: ship the app, and (later) move the account to a company if you form one.

## Contributing

This repo is the home of the Stripe setup playbook. Open issues and pull requests here; Neo pulls the skill from this repo, so nothing you merge gets overwritten. Stripe changes its screens and prices often: a PR that brings a step up to date is the most useful kind.

## More free playbooks

[neo-playbooks](https://github.com/Nuro-Finance/neo-playbooks) lists every free playbook for building with AI agents. Star it to hear about new ones.

## Licence

MIT. Built with Neo.
