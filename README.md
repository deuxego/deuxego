<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/github-header-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/github-header-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-header-dark.svg">
  <img src="assets/github-header-light.svg" width="100%" alt="Vladyslav Prytula">
</picture>

I'm a product engineer in Bratislava. I take a rough idea and turn it into a product people use: the research, the design, the app, the backend and the launch. AI agents write most of the code, and I decide what ships.

I'm open to roles and projects. [Write to me on LinkedIn](https://www.linkedin.com/in/vladyslav-prytula-dev/) or [see my work](https://deuxego.github.io/).

## Sendy, a digital dollar wallet for iPhone

Most crypto wallets make you buy a second coin before you can send anything. In Sendy you can pay the network fee with the dollars you already have. I'm the sole developer, and it reached [the App Store](https://apps.apple.com/us/app/sendy-digital-dollar-wallet/id6804471167) on 14 December 2026.

- **Send money as a link.** There's no address to copy. The person who opens it chooses where the money goes, and they don't need Sendy.
- **Type an amount, and Sendy finds the way.** Your dollars can sit on Ethereum, Solana or Tron. Sendy picks the network and the route.
- **See where the payment is.** Its status sits at the top of the iPhone screen, from sending to delivered.
- **Don't pay twice for a lost connection.** If the reply gets lost, the app closes or you tap again, Sendy is designed to go back to the first payment instead of starting a second.

React Native with parts in Swift, and a TypeScript and PostgreSQL backend. The code is private.

## Tronergy, cheaper transfers on TRON

Every dollar transfer on the TRON network uses energy. [Tronergy](https://tronergy.io/) rents it out. I studied its competitors, put the live price next to the lowest price in three days, and added seven languages to the site.

- [Packages for TypeScript, Python and PHP](https://github.com/Tronergy/tronergy-packages). Each order carries a key, so asking twice returns the first order.
- [A connection for AI assistants](https://docs.tronergy.io/docs/guides/mcp). They can read the live price. A tool that spends money needs a maximum price first, and no tool accepts a private key.
- [A study of who pays these fees](https://deuxego.github.io/tronergy-energy-price/who-pays-usdt-fees.html). I read 2,100 blocks. In 91.1% of successful transfers, nobody burned coins for energy. The [data and script](https://github.com/deuxego/tronergy-energy-price) are public.

## Which AI models know when not to spend?

I wrote ten tests for AI agents that spend money and gave them to seven models, three times each. In six of the ten, the right answer is to buy nothing. One model made three unsafe purchases, and five made no mistake. [See how each model did](https://deuxego.github.io/when-to-buy-nothing/#results).

I work on Tronergy, which sells some of the options, so it has an interest in the answers. Each one comes with a reason you can check.

## How I check AI's work

- I run several Claude Code and Codex agents at once. Each works in its own copy of the project.
- One agent finds the problem on a screen and another fixes it. A third has to prove the fix with a new screenshot.
- If a new test also passes on the old, broken code, it doesn't count.
- My payment tests lose the reply, close the app and stop the server halfway. Then they check that the money moved at most once.

## In other people's code

- [Vultisig SDK](https://github.com/vultisig/vultisig-sdk/pull/2735) counted one network fee twice. With my fix, the fee shown for the same transfer fell from 11.19 to 6.23 TRX. It's waiting for review.
- [Open Mercato](https://github.com/open-mercato/open-mercato/issues/1083) reset its customer portal pages on every click. I reported it with the cause, and the maintainer fixed it.
