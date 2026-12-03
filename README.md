> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Kairos Execution

[![CI](https://github.com/Bruce848647703/kairos-execution/actions/workflows/ci.yml/badge.svg)](https://github.com/Bruce848647703/kairos-execution/actions/workflows/ci.yml)

> The **trade execution** module of the Kairos quant series — a **self-built, lightweight, pure in-memory simulation** execution framework (OMS + execution algorithms + TCA).

`kairos_execution` provides an order management system (state machine + event log), simulated broker matching (fill latency, participation-rate partial fills, slippage, limit/stop), four classic execution algorithms (TWAP / VWAP / Iceberg / Implementation Shortfall), and transaction cost analysis (TCA). All core code is original; the only dependencies are `numpy` and `pandas`.

> ⚠️ **This project is a simulation execution / algorithm research framework. It does not connect to any real broker channel and does not place live orders.**
> All matching, fills, and account changes are offline, deterministic in-memory simulations, intended solely for backtesting execution algorithms and for teaching.

## Features
- **In-memory OMS (`OrderManagementSystem`)**: a self-built order state machine `PENDING → ACCEPTED →(PARTIAL)→ FILLED` (and `CANCELLED/REJECTED`); illegal transitions (fill after filled / cancel after filled, etc.) raise exceptions; full `event_log`, with lookups by id / parent order / active status.
- **Simulated broker (`SimBroker`)**:
  - **Fill latency**: an order can only fill on the `latency`-th bar after submission;
  - **Participation-rate partial fills**: per-bar fill volume cap = `participation_rate × bar.volume`; the excess carries over and accumulates;
  - **Slippage**: market/stop fill prices are shifted in the unfavorable direction by `slippage_bps`;
  - **Limit matching**: buy orders fill when `low ≤ limit`, sell orders when `high ≥ limit`;
  - **Stop matching**: after the price crosses the trigger price it converts to market (on a gap, it fills at the open price).
- **Execution algorithms (parent order → child order scheduling)**: `TWAP` (uniform time slicing), `VWAP` (slicing by volume distribution), `Iceberg` (reveals only a small amount, replenishing in batches), `ImplementationShortfall` (front-loaded decaying slicing that trades off impact and risk). Quantity splitting strictly guarantees that "the sum of child quantities == parent quantity".
- **Transaction cost analysis (`tca`)**: arrival price / decision price, slippage (bp), fill ratio, realized spread, market impact (a simple square-root participation-rate estimate), implementation shortfall (IS), aggregated into a `TCAReport`.
- **Testable, reproducible**: ships with synthetic OHLCV market data `sim`; examples and tests are all offline, use a fixed seed, and are purely in memory.
- **Real data access (`realdata`)**: converts the real A-share daily CSV (back-adjusted hfq) from the kairos-data repo into this package's `Bar` sequence (`load_bars` / `load_ohlcv_frame`, read-only, offline); a companion example compares TWAP / VWAP / IS TCA on real bars.

## Installation
```bash
python -m venv .venv && source .venv/bin/activate
pip install -e .            # or pip install numpy pandas
pip install -e ".[dev]"     # when you need to run tests
```

## Quick Start
### ① OMS: manually drive the order state machine
```python
from kairos_execution import OrderManagementSystem, Order, OrderType, Side

oms = OrderManagementSystem()
o = Order(order_id="O1", symbol="SIM", side=Side.BUY, qty=10, order_type=OrderType.MARKET)
oms.submit(o)                                  # PENDING
oms.accept("O1")                               # ACCEPTED
oms.partial_fill("O1", 4, 100.0, bar=1)        # PARTIAL
oms.fill("O1", 101.0, bar=2)                   # FILLED (consumes the remaining 6)
print(o.status, o.filled_qty, o.avg_fill_price)
print([e.action for e in oms.event_log])       # submit/accept/partial_fill/fill
```

### ② Execution algorithms + simulated matching + TCA
```python
from kairos_execution import (Account, Order, OrderType, Side, SimBroker,
                              VWAP, execute_children, make_ohlcv, to_bars, analyze)

bars = to_bars(make_ohlcv(n_bars=60, seed=9, base_volume=200_000), "SIM")
parent = Order("P", "SIM", Side.BUY, 10000, OrderType.MARKET)
broker = SimBroker(account=Account(cash=1e7), latency=0,
                   participation_rate=0.10, slippage_bps=3.0)
children = VWAP().schedule(parent, bars)        # slice by volume
fills = execute_children(broker, children, bars, "SIM")
report = analyze(parent, fills, bars=bars, arrival_price=bars[0].open)
print(report.fill_ratio, report.slippage_bps, report.realized_spread_bps)
```

See [`examples/demo.py`](examples/demo.py) for a full runnable example (comparing slippage / fill ratio of TWAP and VWAP).

## Real-Data Execution TCA
[`examples/real_execution_tca.py`](examples/real_execution_tca.py) compares three execution algorithms on **real A-share daily bars**: load real bars (`realdata.load_bars`) → take the most recent `window` bars as the execution window → build the parent order → split it into child orders with TWAP / VWAP / ImplementationShortfall respectively → match on the real bars through `SimBroker` (latency=1, per-order per-bar participation cap of 10%, slippage 2bp, commission 0.03%) → `analyze` produces TCA (arrival price / decision price / benchmark VWAP / slippage bp / fill ratio / implementation shortfall / impact) → compare and write results to disk.

```bash
python examples/real_execution_tca.py \
    --csv /path/to/kairos-data/data/ashare/sh600519.csv   # optional --qty --window --side
```
产物写入 `research/real_execution/`：`REPORT.md`（中文报告：窗口、父单占成交量比、
三算法成交率/均价/滑点bp/相对VWAP/IS 对比表 + 解读）、`tca.json`、`fills_twap.csv`。

```python
from kairos_execution import load_bars, load_ohlcv_frame
bars = load_bars("sh600519.csv", last_n=60)   # 日期升序，index 重排 0..n-1
frame = load_ohlcv_frame("sh600519.csv")      # DatetimeIndex + float64 OHLCV
```

> **数据声明**：真实行情来自本系列 [`kairos-data`](../kairos-data) 仓库
> `data/ashare/<symbol>.csv`（腾讯/新浪公开接口的**后复权 hfq** 日线，本仓库只读引用、
> 不再分发）。hfq 价格水平被整体放大，但收益率正确——本项目 TCA 成本指标一律以
> **基点(bp)** 表示，与价格水平无关；`volume` 单位为手，父单数量与其同口径即可。
> 数据不保证准确、完整或及时，仅用于研究与教学，任何结果**不构成投资建议**。
> 示例本身离线运行、纯内存模拟，不联网、不接任何真实券商。

## API 概览
| 模块 | 关键对象 | 说明 |
|---|---|---|
| `types` | `Side` `OrderType` `OrderStatus` `Order` `Fill` `Position` `Account` `Bar` | 核心数据类型 |
| `oms` | `OrderManagementSystem` `OrderEvent` `IllegalTransitionError` | 订单状态机 + 事件日志 |
| `broker` | `Broker` `SimBroker` `execute_children` `fills_to_frame` | 抽象券商 + 模拟撮合 |
| `algos` | `TWAP` `VWAP` `Iceberg` `ImplementationShortfall` `ExecutionAlgo` | 执行算法（父单→子单） |
| `tca` | `analyze` `TCAReport` `slippage_bps` `fill_ratio` `realized_spread_bps` `market_impact_bps` | 交易成本分析 |
| `sim` | `make_ohlcv` `to_bars` | 合成 OHLCV 行情（离线可复现） |
| `realdata` | `load_bars` `load_ohlcv_frame` | 真实 A 股日线 CSV（hfq，只读）→ Bar 序列 |

## 设计要点
- **关注点分离**：`OMS` 只管订单生命周期与事件日志；`SimBroker` 只做「订单 ↔ 行情」撮合并更新账户；
  `algos` 只负责把父单拆成带时序的子单。三者解耦，状态机可被独立、确定性地测试。
- **严格状态机**：迁移表 `_TRANSITIONS` 显式列出合法路径，任何非法迁移立即抛 `IllegalTransitionError`，把 bug 暴露在最早处。
- **数量守恒**：`_allocate` 用最大余额法（整 lot）或末位补齐（浮点）保证「子单量之和 == 父单量」，避免累计误差。
- **参与率与延迟**：撮合以「到期 bar + 参与率上限」驱动部分成交与顺延，贴近真实执行的容量约束。
- **TCA 方向约定**：成本类指标以基点表示，**正数=不利**；方向由 `Side`（买 +1 / 卖 -1）统一处理。
- **防未来函数**：切片计划只用给定的量价分布；撮合在第 `created_bar + latency` 根 bar 才发生。

## 测试
```bash
make test          # 或 python -m pytest -q
```
覆盖：TWAP 均匀切分与求和、VWAP 正比成交量、Iceberg 显露上限与累计、OMS 正常/非法状态迁移与事件日志、
SimBroker 限价/止损撮合、参与率部分成交累积、成交延迟、滑点、账户更新、TCA 各指标数值，
以及 `realdata` 的真实 OHLCV CSV 解析（升序、字段/类型、脏数据剔除、取最近 N 根，全部离线用 tmp 小 CSV）。

## 项目结构
```
kairos_execution/   核心包（types / oms / broker / algos / tca / sim / realdata）
examples/           可运行示例（demo.py 合成行情；real_execution_tca.py 真实 A 股 bar + TCA）
research/           示例产物（real_execution/ 的 REPORT.md + tca.json + fills_twap.csv 入库）
tests/              pytest 测试
```

## 许可
MIT © 2026 Bruce848647703，见 [LICENSE](LICENSE)。

## 参考与致谢
本项目为**独立原创实现**，未复制任何第三方代码。设计思路受业界通用执行范式
（OMS 订单状态机与事件溯源、TWAP / VWAP / Iceberg / Implementation Shortfall 执行算法、
部分成交与成交延迟的模拟撮合、TCA 的到达价 / 滑点 / 成交率 / 实现差额分解）启发，
在此向开源量化社区致谢。算法与接口均为本仓库自研，且仅用于模拟与研究，不接任何真实券商。


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
