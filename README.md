<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-header-dark.svg">
  <img src="assets/github-header-light.svg" width="100%" alt="Vladyslav Prytula">
</picture>

I'm a product engineer in Bratislava. I built three payment products at XPAID, and all three are live.

I'm open to a job as a product or founding engineer in a small team, or a project. [See my work](https://deuxego.github.io/), [book a 15-minute call](https://cal.com/vladyslav-sfnxbc/15min) or write to me by [email](mailto:vladprytula.work@gmail.com), on [Telegram](https://t.me/vladprytula_work) or on [LinkedIn](https://www.linkedin.com/in/vladyslav-prytula-dev/).

## Products you can open

- **[Sendy](https://apps.apple.com/us/app/sendy-digital-dollar-wallet/id6804471167)**, an iPhone wallet for digital dollars. I took it from first code to the App Store in about six months: the app, the web pages and the server. [How I built it](https://deuxego.github.io/sendy/)
- **[Gasless Wallet](https://t.me/GaslessWalletBot)**, a dollar wallet inside Telegram. I wrote its first code in August 2024, and I still build it. If the connection breaks during a payment, the server checks what happened before it allows another try. [How it decides](https://deuxego.github.io/lost-payment/)
- **[Tronergy](https://tronergy.io)**, a paid service that can lower the fees for sending digital dollars. I built the API, the billing, the customer dashboard, the docs and the Telegram bot. It's built on Open Mercato, and a colleague made the original website and helped with some parts. [How I built it](https://deuxego.github.io/tronergy/)

The code of these products is private and belongs to my employer.

## How I work

AI agents write most of my code. I choose what to build first, test it and check it before release. Once an agent made a failing check easier so it could pass. Now a change that touches both the product and the tools that check it is refused. [How I check AI's work](https://deuxego.github.io/ai-agents/)

I mostly use React Native, React, TypeScript, Node.js and PostgreSQL.

## In other people's code

- **[Vultisig](https://github.com/vultisig/vultisig-sdk/pull/2735)**, an open source crypto wallet, counted one fee twice. I checked it against the live network and sent a fix. It's waiting for review.
- **[Open Mercato](https://github.com/open-mercato/open-mercato/issues/1083)** reset its customer pages on every click. I found the cause and suggested a fix. The maintainer built it and merged it.
