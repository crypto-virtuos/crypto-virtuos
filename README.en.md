<p align="center">
  <img src="https://raw.githubusercontent.com/crypto-virtuos/crypto-virtuos/main/assets/console.svg" width="100%" alt="Virtuos · Software Engineer in Test · Test platforms and trading systems">
</p>

<p align="center"><a href="https://github.com/crypto-virtuos">简体中文</a> · <b>English</b></p>

<p align="center"><a href="#about-me">About me</a> · <a href="#projects">Projects</a> · <a href="#trading-tests">Trading tests</a> · <a href="#toolbox">Toolbox</a> · <a href="#ai-in-testing">AI in testing</a></p>

## About me

I'm **Virtuos**, a software engineer in test. Over the past decade, I've worked on data products, mobile apps, Web3 wallets and trading systems. I build test platforms, write automation and coordinate release testing.

When a screen says **“Order canceled,” did the user actually get their funds back?** I trace orders, fills and ledger entries to answer that question, then turn the check into a regression test the team can run on the next release.

## Projects

### [TestForge](https://github.com/crypto-virtuos/test-forge) · Quality engineering platform

I built a workspace for API regression, balance reconciliation, browser checks and load testing. Each run keeps its input snapshot so a teammate can replay the failure after a fix.

[![TestForge dashboard](https://raw.githubusercontent.com/crypto-virtuos/test-forge/master/docs/dashboard.png)](https://github.com/crypto-virtuos/test-forge/blob/master/docs/tutorial.md)

Explore the guides in Chinese · [Replay a duplicate fill](https://github.com/crypto-virtuos/test-forge/blob/master/docs/tutorial.md) · [Eight practical labs](https://github.com/crypto-virtuos/test-forge/blob/master/docs/labs.md) · [Compare k6 runs](https://github.com/crypto-virtuos/test-forge/blob/master/docs/performance.md)

### [Product Wiki](https://github.com/crypto-virtuos/product-wiki) · Exchange product documentation

I document permissions, state transitions, calculations and acceptance tests for spot trading, perpetuals, copy trading and liquidation. [Read the wiki in Chinese](https://crypto-virtuos.github.io/product-wiki/).

## Trading tests

A simulated limit buy for 4 BTC at 50,200 USDT fills 1 BTC at 50,100 and 2 BTC at 50,200. The remaining order is canceled. The fixture charges a 0.1% fee in BTC.

| Check | Expected outcome |
| --- | --- |
| Order | 3 BTC filled, 1 BTC canceled, no duplicate fill IDs |
| Released funds | 50,200 USDT for the unfilled quantity plus 100 USDT in price improvement. Nothing remains frozen. |
| Settlement | 150,500 USDT spent, 0.003 BTC in fees, 2.997 BTC credited |

<details>
<summary><b>Run the example locally</b> · Git and Python 3.9+</summary>

```sh
git clone https://github.com/crypto-virtuos/test-forge.git
cd test-forge
python3 forge.py
```

Open <code>reports/index.html</code>. Expect four HTTP checks and one reconciliation to pass. The demo uses a local mock and requires no trading account.

[Fixture](https://github.com/crypto-virtuos/test-forge/blob/master/exchange-testing/spot/demo.json) · [Reconciliation code](https://github.com/crypto-virtuos/test-forge/blob/master/tools/reconciliation/spot.py)

</details>

## Toolbox

| Area | Tools |
| --- | --- |
| Platform development | Python, Go, Gin, TypeScript, Vue, React, MySQL |
| Automation | Playwright, Appium, WebSocket, SQL |
| Performance and delivery | k6, Grafana, Docker, Kubernetes, GitHub Actions |

## AI in testing

I use Codex and Claude to draft scripts, group recurring defects and identify missing cases. I review normal flows, failures and permissions against explicit acceptance criteria. Deterministic checks independently recalculate balances.

[Review logic](https://github.com/crypto-virtuos/test-forge/blob/master/platforms/review.py) · [Visual regression](https://github.com/crypto-virtuos/test-forge/blob/master/docs/connections.md) · [Discuss a test case](https://github.com/crypto-virtuos/crypto-virtuos/issues)
