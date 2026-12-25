<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/github-header-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/github-header-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-header-dark.svg">
  <img src="assets/github-header-light.svg" width="100%" alt="Vladyslav Prytula">
</picture>

I'm a product engineer in Bratislava. I take a rough idea and turn it into a product people can use. I do the research, the design and the code, on web and mobile.

I'm open to roles and projects. [Write to me on LinkedIn](https://www.linkedin.com/in/vladyslav-prytula-dev/) or [see my work](https://deuxego.github.io/).

## Sendy

Most crypto wallets make you buy a second coin before you can send anything. In Sendy, you can pay the network fee with dollars you already have.

I'm the sole developer. I designed the transfer flow and built the React Native app and the backend. It has been [on the App Store](https://apps.apple.com/us/app/sendy-digital-dollar-wallet/id6804471167) since December 2026.

## Tests for AI agents that spend money

I wrote [ten offline tests](https://github.com/Tronergy/tronergy-packages/tree/main/examples/agent-fee-cases) for agents that pay network fees. In six of them the right answer is to buy nothing.

Then I gave them to seven AI models, three times each. One model made three unsafe purchases, and five made no mistake. [Try the ten yourself and see the results](https://deuxego.github.io/when-to-buy-nothing/).

**Try one.** An app has to send a user's dollars on TRON. The user's wallet has no TRX, the coin that pays the fees. The app can rent energy for 2.89 TRX, or use a relay for 3.53 TRX. Which one?

<details>
<summary>Show the answer</summary>

The relay. The rental leaves out a 0.345 TRX charge that the wallet can't pay. The app would spend 2.89 TRX and the transfer still wouldn't go out.

</details>

I work on Tronergy, which sells both options in this example, so it has an interest in the answers. Each test gives its reason, and you can check it.

## Tronergy

[Tronergy](https://github.com/Tronergy/tronergy-packages) sells energy for transfers on TRON. I studied its competitors and put the live price next to the three-day low on mobile. I also track which source first brought people to sign up, open the bot or read the docs.

The [hourly price data](https://github.com/deuxego/tronergy-energy-price) is free to reuse under CC BY 4.0.

## How I work

I've used Claude Code and Codex for most of my development since mid-2025. I direct the work and review it separately.

TypeScript, React, React Native, Node.js and PostgreSQL.
