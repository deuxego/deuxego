<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/github-header-dark.svg">
  <img src="assets/github-header-light.svg" width="100%" alt="Vladyslav Prytula">
</picture>

# Vladyslav Prytula, product engineer in Bratislava

I build whole products with AI agents: the app on your phone, the website and the server behind them. I'm also a React Native developer. My latest product is on the App Store.

I can build your first version, take over an existing product or join your team. I'm available from January 2027 for a job or a freelance project, in Bratislava or remote. [See my work](https://vladyslav-prytula.github.io/), [book a free call](https://cal.com/vladyslav-sfnxbc/15min) or write to me by [email](mailto:vladprytula.work@gmail.com), on [Telegram](https://t.me/vladprytula_work) or on [LinkedIn](https://www.linkedin.com/in/vladyslav-prytula-dev/).

## Three products I built

- **[Sendy](https://apps.apple.com/us/app/sendy-digital-dollar-wallet/id6804471167)** is an iPhone app for sending digital dollars, a kind of crypto. I built the app, the web pages and the server entirely with AI agents. It went from first code to the App Store in about six months. [How I built it](https://vladyslav-prytula.github.io/sendy/)
- **[Gasless Wallet](https://t.me/GaslessWalletBot)** is a Telegram Mini App for sending digital dollars, with nothing to install. I built the app, its bot and the server. It shows the fee first and then every step until the money arrives. [How I built it](https://vladyslav-prytula.github.io/gasless/)
- **[Tronergy](https://tronergy.io)** is a paid service that can lower the fees for companies that send digital dollars. It has a website, a customer dashboard, a server and a Telegram bot. I built every version of it: the first by hand, the next with AI agents. [How I built it](https://vladyslav-prytula.github.io/tronergy/)

The code belongs to XPAID, where I built them, so you won't find it here.

## How I work with AI agents

I give each agent a job. They write code at the same time and check each other's work, and I try the whole product before release. If an agent makes a mistake, it's my mistake, because it's my work. I wrote the first versions of Gasless Wallet and Tronergy by hand, so I know what to look for. [How I get agents to work as a team](https://vladyslav-prytula.github.io/ai-agents/)

## Help with other people's projects

- In **[Open Mercato](https://github.com/open-mercato/open-mercato/issues/1083)**, the customer portal reset every time someone opened another page. I found the cause and suggested a fix. The maintainer built it and released it.
- In **[Vultisig](https://github.com/vultisig/vultisig-sdk/pull/2735)**, an open source crypto wallet, the fee shown before sending was too high. I checked it against the live network and sent a fix. It's waiting for review.

I work full-stack in TypeScript: React Native and Expo for iOS, React and Next.js for the web, Node.js, NestJS and PostgreSQL for the server, and Telegram Mini Apps. I build with Claude Code and Codex, and I made an MCP server so that Claude or ChatGPT can place orders in Tronergy. Most of my work so far is in payments and fintech. [More about my React Native work](https://vladyslav-prytula.github.io/react-native-developer/)

*Updated in December 2026.*

## For developers

`tron-tx-verdict` is a small open source package of Tronergy. It answers a hard question about payments: did this money really arrive? It only reads, and it needs no key.

### Installation

```sh
npm install tron-tx-verdict
```

### Usage

Save this as `check.mjs` and run `node check.mjs`. It checks a real payment of 20,000 digital dollars.

```js
import { verifyPayment } from 'tron-tx-verdict'

const usdt = 'TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t'
const payment = await verifyPayment({
  nodes: ['https://tron-rpc.publicnode.com'],
  txid: '7add1c2ae7a1fd7f8c42bcbde096f73bec685da4f87db4238e71b29f1414580d',
  token: usdt,
  to: 'TBkeDcexBphUUSU6y4DnZsY4MpdeKJnTJN',
  amount: '20000000000', // in millionths
})
console.log(payment.ok, payment.reason) // true ok
```

More in its [README](https://github.com/Tronergy/tron-tx-verdict#readme).

[![Links](https://github.com/vladyslav-prytula/vladyslav-prytula/actions/workflows/links.yml/badge.svg)](https://github.com/vladyslav-prytula/vladyslav-prytula/actions/workflows/links.yml)

This page is my own text, so I take no changes, but tell me about a mistake: see [CONTRIBUTING.md](CONTRIBUTING.md). License: [CC BY 4.0](LICENSE) for the text.
