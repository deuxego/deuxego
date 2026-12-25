<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-header-dark.svg">
  <img src="assets/github-header-light.svg" width="100%" alt="Vladyslav Prytula">
</picture>

I can build your whole product: the app, the server and the release. I've done it three times at XPAID, and all three payment products are live.

I'm open to a job as a product or founding engineer in a small team, or a project. [See my work](https://deuxego.github.io/), [book a 15-minute call](https://cal.com/vladyslav-sfnxbc/15min) or write to me by [email](mailto:vladprytula.work@gmail.com), on [Telegram](https://t.me/vladprytula_work) or on [LinkedIn](https://www.linkedin.com/in/vladyslav-prytula-dev/).

## Products you can open

- **[Sendy](https://apps.apple.com/us/app/sendy-digital-dollar-wallet/id6804471167)** is an iPhone wallet for digital dollars. You choose who gets the money and how much, and the app picks the network. I took it from first code to the App Store in about six months. [How I built it](https://deuxego.github.io/sendy/)
- **[Gasless Wallet](https://t.me/GaslessWalletBot)** is a dollar wallet inside Telegram. When a connection drops in the middle of a payment, the server looks for proof before it allows another try. I wrote its first code in August 2024. [How it decides](https://deuxego.github.io/lost-payment/)
- **[Tronergy](https://tronergy.io)** is a paid service that can cut what companies pay to send dollars. I built the API, billing, customer dashboard, docs and Telegram bot on Open Mercato, an open source platform. [How I built it](https://deuxego.github.io/tronergy/)

The code is private and belongs to my employer.

## How I work

AI agents write most of my code, and they can't loosen the checks. One of them tried, so now a change that touches both the product and the tools that check it is refused. The closer a change is to money, the more it has to pass. [How I check AI's work on payment apps](https://deuxego.github.io/ai-agents/)

I mostly use React Native, React, TypeScript, Node.js and PostgreSQL.

## In other people's code

- **[Vultisig](https://github.com/vultisig/vultisig-sdk/pull/2735)**, an open source crypto wallet, counted one fee twice. I checked it against the live network and sent a fix. It's waiting for review.
- **[Open Mercato](https://github.com/open-mercato/open-mercato/issues/1083)** reset its customer pages on every click. I found the cause and suggested a fix. The maintainer built it and merged it.
