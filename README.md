<p align="center">
  <img src="https://raw.githubusercontent.com/crypto-virtuos/crypto-virtuos/main/assets/console.svg" width="100%" alt="Virtuos · 测试开发工程师 · 自动化测试平台与交易系统质量保障">
</p>

<p align="center"><b>简体中文</b> · <a href="https://github.com/crypto-virtuos/crypto-virtuos/blob/main/README.en.md">English</a></p>

<p align="center">
  <a href="#关于我">关于我</a> · <a href="#代表项目">代表项目</a> · <a href="#交易测试">交易测试</a> · <a href="#技术栈">技术栈</a> · <a href="#ai-与测试">AI 与测试</a>
</p>

## 关于我

你好，我是 **Virtuos**，一名写代码、做平台，也负责版本交付的测试开发工程师。过去十多年，我从数据产品和移动应用测试一路做到 Web3 钱包与数字资产交易系统。

我喜欢追问一个问题。**页面显示“撤单成功”时，用户的钱真的解冻了吗？** 为了回答它，我会把订单、成交明细和资金流水串起来，写成能反复执行的检查。下一个版本上线前，团队就可以直接复用这条用例。

## 代表项目

### [TestForge](https://github.com/crypto-virtuos/test-forge)  ·  自动化测试与质量管理平台

我在这个开源项目中把接口回归、资金对账、页面巡检和压测放进同一个工作台。失败时保留当时的输入，方便修复后用同一份数据重跑。

[![TestForge 质量概览，点击进入图文教程](https://raw.githubusercontent.com/crypto-virtuos/test-forge/master/docs/dashboard.png)](https://github.com/crypto-virtuos/test-forge/blob/master/docs/tutorial.md)

| 你想试什么 | 从这里开始 |
| --- | --- |
| 找出一笔重复成交，修正后复测 | [跟着截图完成第一次回归](https://github.com/crypto-virtuos/test-forge/blob/master/docs/tutorial.md) |
| 模拟页面错位、行情跳号或漏写断言 | [八类任务实操](https://github.com/crypto-virtuos/test-forge/blob/master/docs/labs.md) |
| 比较两轮压测的 P95、吞吐量与机器负载 | [性能实验室与节点调度](https://github.com/crypto-virtuos/test-forge/blob/master/docs/performance.md) |

### [Product Wiki](https://github.com/crypto-virtuos/product-wiki)  ·  交易产品知识库

我把现货、永续合约、跟单、清算与风控等业务拆成角色权限、状态流转、计算公式和验收用例。评审需求时，产品、研发和测试可以对照同一套规则讨论边界。

[在线阅读](https://crypto-virtuos.github.io/product-wiki/) · [浏览源文档](https://github.com/crypto-virtuos/product-wiki/tree/main/wiki)

## 交易测试

**一笔限价买单，委托 4 BTC，限价 50,200 USDT。** 第一笔以 50,100 成交 1 BTC，第二笔以 50,200 成交 2 BTC，随后撤销剩余委托。在这个模拟用例中，手续费按成交量的 0.1% 从 BTC 扣除。

| 检查项 | 预期结果 |
| --- | --- |
| 订单终态 | 成交 3 BTC，撤销 1 BTC，成交编号不能重复 |
| 资金释放 | 未成交部分释放 50,200 USDT，首笔成交价差释放 100 USDT，最终冻结为 0 |
| 资产到账 | 支出 150,500 USDT，手续费 0.003 BTC，净到账 2.997 BTC |

<details>
<summary><b>在本机运行这个例子</b> · 只需 Git 和 Python 3.9+</summary>

```sh
git clone https://github.com/crypto-virtuos/test-forge.git
cd test-forge
python3 forge.py
```

运行后打开 <code>reports/index.html</code>。默认四项接口检查和一项对账都应通过。尝试在样例副本中把 <code>actual.frozen_quote</code> 从 <code>"0"</code> 改成 <code>"1"</code>，再按<a href="https://github.com/crypto-virtuos/test-forge/blob/master/docs/tutorial.md">教程</a>重跑。整个练习使用本地模拟数据，无需交易账号。

[查看测试数据](https://github.com/crypto-virtuos/test-forge/blob/master/exchange-testing/spot/demo.json) · [阅读对账代码](https://github.com/crypto-virtuos/test-forge/blob/master/tools/reconciliation/spot.py)

</details>

## 技术栈

| 方向 | 常用工具与实践 |
| --- | --- |
| 平台开发 | Python、Go、Gin、TypeScript、Vue、React、MySQL |
| 自动化 | Playwright、Appium、WebSocket、SQL 数据校验 |
| 性能与交付 | k6、Grafana、Docker、Kubernetes、GitHub Actions |

## AI 与测试

我用 Codex 和 Claude 辅助编写脚本、整理历史缺陷、补充异常路径。用例评审时，我会把业务规则拆成明确的断言，检查正常、异常和权限场景，未达标退回，补齐后复审。资金类结果由代码独立复算。

[查看评审实现](https://github.com/crypto-virtuos/test-forge/blob/master/platforms/review.py) · [设计稿与视觉回归](https://github.com/crypto-virtuos/test-forge/blob/master/docs/connections.md) · [交流测试场景](https://github.com/crypto-virtuos/crypto-virtuos/issues)
