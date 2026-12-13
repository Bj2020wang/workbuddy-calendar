# sfc-lean 技术报告

## 用 Lean 4 形式化存量—流量一致宏观模型

| 项目 | 内容 |
|:---|:---|
| 报告版本 | v0.1（2026-12-13） |
| 代码版本 | `50be20b`（main） |
| 工具链 | Lean 4 `v4.37.0-rc2` + Mathlib（本地路径依赖） |
| 代码规模 | 20 个 Lean 文件、2,561 行；147 条定理/引理、123 个定义/结构、97 个编译期数值实例 |
| 验证状态 | `lake build` 通过；无 `sorry` / `admit` / `axiom` |
| 上游对接 | Econlib v0.1.4-rc3 的 `AggregateFunctional`、`MarketClearing`（Apache-2.0，上游 `d7bd947`） |

---

## 摘要

本文报告 **sfc-lean**：一个用 Lean 4 形式化的存量—流量一致（Stock-Flow Consistent, SFC）宏观模型库。SFC 模型的核心不是某一条行为方程，而是“每一笔交易必有对手方、每一个部门的赤字必对应其净金融资产变动”的会计一致性；这类恒等式在手工推导和仿真代码中极易出现“账对不上但被数值误差掩盖”的问题。本项目把核算层写成依赖类型系统中的结构体与定理，由 Lean 内核逐步检查：账不平，编译不过。

报告覆盖核算内核、SIM、PC、财政规则、开放经济、净外国资产、商业银行与内生货币、信贷周期、准备金与货币政策传导、浮动汇率、六部门集成模型，以及行为层与冲击级脉冲响应；并给出与 Econlib 聚合/市场出清接口的对接。全部结论在有理数 $\mathbb{Q}$ 上精确成立，辅以 97 个编译期数值实例、三个独立 Python 数值实现和 GitHub Actions 持续集成。当前版本不追求一般均衡闭环，而是提供一套可复用、可审计、可组合的 SFC 核算与动态内核。

**关键词**：存量—流量一致模型；Lean 4；形式化验证；宏观会计；财政规则；银行信贷；Econlib

## Abstract

We present **sfc-lean**, a Lean 4 formalization of stock-flow consistent (SFC) macroeconomic models. The contribution is not a single behavioural equation but a machine-checked accounting kernel: every transaction has a counterparty, every sectoral deficit corresponds to a change in net financial assets, and every balance sheet closes by construction. The library formalizes the accounting layer as dependent structures and theorems checked by Lean's kernel, then layers behaviour and dynamics on top. It covers the SIM and PC models, fiscal rules, open-economy accounting, net foreign assets, commercial banking and endogenous money, credit cycles, reserve requirements and monetary transmission, floating exchange rates, a six-sector integrated model, behavioural consumption, and shock-level impulse responses. All results are stated over exact rationals; 97 compile-time numerical instances, three independent Python implementations, and a CI workflow exercise the theorems. We also provide an interface to Econlib's aggregation and market-clearing API. The current release favours auditability and composition over a single closed general-equilibrium model.

**Keywords**: stock-flow consistent models; Lean 4; formal verification; macroeconomic accounting; fiscal rules; banking; Econlib

---

## 1. 引言

### 1.1 问题：SFC 模型的“账”

Godley 与 Lavoie 的 SFC 框架把经济描述为一组相互勾稽的部门预算约束、资产负债表和交易矩阵。模型规模一大，手工推导就会出现三类错误：流量与存量不勾稽、部门赤字与金融资产变动不匹配、仿真代码的数值误差掩盖了会计错误。传统做法是靠会计恒等式手工核对，或者用仿真结果“看起来合理”来背书；两者都不能提供机器可检查的保证。

### 1.2 为什么用 Lean 4

Lean 4 是依赖类型论的定理证明器与编程语言，其内核只接受经过类型检查和证明检查的项。把 SFC 核算写成 Lean 结构体后，“列和为零”“行和为零”“期末存量 = 期初存量 + 流量”不再是注释或假设，而是结构体字段和定理结论；任何破坏会计一致性的模型修改都会在编译期失败。Mathlib 提供了有序域、有限和、极限与拓扑等基础库，使“收敛到稳态”这类动态命题也能形式化。

### 1.3 与现有工作的关系

Econlib 等形式化经济学库重点在偏好、博弈、机制设计与一般均衡存在性；SFC 文献重点在部门会计与宏观动态。两者的交集——**把 SFC 的会计约束接入可复用的聚合/出清接口**——此前缺少工程化实现。本项目一方面把 SFC 核算与动态写成 Lean 定理，另一方面把资产负债表与交易矩阵接到 Econlib 的 `AggregateFunctional` 与 `ClearsMarket` 上，形成可组合的接口层。

### 1.4 主要贡献

1. **核算内核**：交易矩阵、资产负债表、存量演化账与部门预算的形式化，以及净值守恒、期末平衡、净贷出加总为零三条基础定理。
2. **分层模型库**：17 个模型模块，覆盖封闭/开放经济、银行与内生货币、信贷周期、准备金、汇率、六部门集成与行为层。
3. **精确动态**：在 $\mathbb{Q}$ 上给出稳态条件、闭式路径解与收敛/发散判据；避免浮点误差。
4. **冲击级测试**：一次性支出、一次性增税、永久支出的脉冲响应闭式解，并用独立 Python 实现逐项交叉验证。
5. **Econlib 接口**：在工具链不兼容的约束下，原样引入上游两个模块，证明 SFC 资产负债表与交易矩阵满足其市场出清接口。
6. **可复现工程**：无 `sorry`/`axiom`、97 个编译期数值实例、CI 与三套独立数值脚本。

---

## 2. 形式化设计

### 2.1 核算内核

核心结构只有四个：交易矩阵、资产负债表、存量演化账、部门预算。

```lean
structure TMatrix (F S : ℕ) where
  val : Fin F → Fin S → ℚ
  balanced : ∀ f : Fin F, ∑ s : Fin S, val f s = 0

structure BSheet (S I : ℕ) where
  val : Fin S → Fin I → ℚ
  balanced : ∀ i : Fin I, ∑ s : Fin S, val s i = 0
```

第一行是“凡事必有来处，必有去处”：每个 flow 在各扇区之间的净额之和为零。第二行是“每种工具的资产等于负债”：每列净头寸之和为零。由此得到三条基础定理：

- `total_net_worth_zero`：封闭经济各部门净值之和为零；
- `closing_balanced`：期初各工具列平衡且本期流量列平衡，则期末仍然平衡；
- `total_net_lending_zero`：若每种工具的流量列和为零，则全经济净贷出之和为零。

这三条定理是后面所有模型的“会计地基”。模型层不重复证明会计恒等式，而是复用这些结构或它们的实例。

### 2.2 三层分离

项目刻意把模型分成三层：

1. **核算层**：只处理“给定行为，账如何走”。例如 `pcStepWith` 接受任意消费值 $c$，先证明净贷出加总为零、银行恒等式保持等纯会计事实。
2. **行为层**：注入消费函数、资产组合、信贷规则等。例如 `pcConsumption` 给出闭式消费解，并证明它与行为方程自洽（`pcStep_consumption_eq`）。
3. **动态层**：把一期映射迭代成路径，证明稳态、闭式解、收敛或发散。例如 `pcPath`、`pcBGap_path`、`pcBGap_tendsto_zero`。

这种分层使“会计错误”和“行为假设错误”可以分开定位：会计定理对任意行为成立；行为定理只依赖显式参数与假设。

### 2.3 有理数、离散时间与精确性

所有存量、流量与参数取 $\mathbb{Q}$，不使用浮点数。SFC 本质上是差分方程，$\mathbb{Q}$ 上的加法、乘法和比较是精确的；这使 `norm_num` 可以在编译期逐项验证具体数值实例，也使 Python 的 `fractions.Fraction` 能与 Lean 的闭式解逐项对齐。连续时间与实数域只在需要拓扑收敛结论时使用（如 `pcBGap_tendsto_zero` 中的 `Tendsto`）。

### 2.4 模块地图

| 层次 | 模块 | 内容 |
|:---|:---|:---|
| 内核 | `Basic` | 交易矩阵、资产负债表、Ledger、Budget |
| 封闭经济 | `SIM`、`PC`、`Rule`、`Shock` | SIM、货币+债券、财政规则、一次性冲击 |
| 开放经济 | `OPEN`、`NFA`、`FLOAT` | 三缺口、净外国资产、浮动汇率与 UIP |
| 银行 | `BANK`、`BANKPC`、`OPENBANK` | 内生货币、银行+PC、银行+开放经济 |
| 金融周期 | `CREDIT`、`RESERVE`、`INTERBANK` | 信贷繁荣/萧条、准备金约束、利率走廊与最后贷款人 |
| 集成 | `MACRO`、`MACROB` | 六部门五工具、行为层、长路径与冲击响应 |
| 审计 | `EDGE`、`SENS`、`Tests` | 边界情形、敏感性、编译期数值实例 |
| 接口 | `Bridge/Econlib` | Econlib 聚合与市场出清接口 |

---

## 3. 模型与主要结果

### 3.1 SIM：最简单的存量—流量模型

SIM 三部门（家庭、企业、政府）四流量。行为方程为

$$
C = \alpha_1 (Y_{-1}-T) + \alpha_2 H_{-1}, \qquad Y = C + G, \qquad H' = H + Y - T - C.
$$

主要结论：

- `steady_iff`：稳态当且仅当 $(1-\alpha_1)(Y-T)=\alpha_2 H$ 且 $T=G$；
- `simGap_pow`：预算偏离 $D(n)=\alpha_1^n D(0)$；
- `simGap_tendsto_zero`：$|\alpha_1|<1$ 时偏离收敛到零。

经济含义：预算不平衡时货币存量每期净增，永不停留；预算平衡且边际消费倾向小于 1 时，偏离按几何速度衰减。

### 3.2 PC：货币与债券

PC 在 SIM 上加入政府债券 $B$。融资恒等式为

$$
\Delta H + \Delta B = G + rB - T.
$$

主要结论：

- `pcSteady_iff`：稳态当且仅当 $T=G+rB$ 且 $(1-\alpha_1)(Y-G)=\alpha_2 H$；
- `pcStep_b_eq`：$b'=(1+\lambda r)b+\lambda(G-T)$；
- `pcBGap_path`：债务缺口 $Gap(n)=(1+\lambda r)^n Gap(0)$；
- `pcBGap_tendsto_zero`：当 $|1+\lambda r|<1$ 时缺口收敛到零。

经济含义：通常 $\lambda>0,r>0$，故 $1+\lambda r>1$，债务缺口按复利放大——这正是需要财政规则的原因。

### 3.3 财政规则

税收随利息调整：$T=t_0+\tau(rB)$。于是

$$
b' = \bigl(1+\lambda r(1-\tau)\bigr)b + \lambda(G-t_0).
$$

- `ruleGap_tendsto_zero`：稳定条件为 $|1+\lambda r(1-\tau)|<1$；$\lambda,r>0$ 时要求 $\tau>1$，即对利息“超额征税”；
- `ruleGap_one_step_zero`：取 $\tau=1+\frac{1}{\lambda r}$ 时，债务缺口一期之后归零。

### 3.4 开放经济与净外国资产

四部门（家庭、企业、政府、国外）加入出口 $X$ 与进口 $M$，每个流量行和为零。`open_three_balances` 给出三缺口关系：

$$
CA = X-M = \text{私人部门净贷出}+\text{政府净贷出}.
$$

`open_world_balanced` 证明四部门净贷出之和为零。NFA 模块给出

$$
NFA(t+1)=NFA(t)+CA(t),
$$

以及两国镜像关系 $X+eY=0$、$CA_h+eCA_f=0$（`nfaPath_mirror`），含汇率折算的镜像见 `exchange_adjusted_mirror`。

### 3.5 商业银行与内生货币

BANK 模块用五部门（家庭、企业、银行、央行、政府）四工具（存款、贷款、准备金、国债）的存量矩阵刻画银行体系：

- `bank_world_balanced`：每种工具资产等于负债，五部门净值之和为零；
- `lend_balanced` / `lend_creates_deposits`：放贷 $\Delta$ 时贷款与存款同时增加 $\Delta$，银行恒等式 $L+R=D+E$ 自动保持——贷款创造存款；
- 坏账核销时贷款与权益同时减少，损失由银行资本吸收。

BANKPC 把银行接入 PC：

- 银行流量：$\Delta L+\Delta B_b+\Delta R=\Delta D+\Delta E$；
- 政府融资：赤字 $=\Delta B_h+\Delta B_b+\Delta R$；
- 部门平衡升级版：家庭储蓄 = 企业借款 + 政府赤字 − 银行留存利润（`sectoral_balance_with_banks`）。

OPENBANK 再加入对外资产，得到完整三部门平衡：

$$
CA=\Delta F_h+\Delta F_b=\text{私人净贷出}+\text{政府净贷出},
$$

等价地，家庭储蓄 = 企业借款 + 赤字 + 对外资产增加 − 银行留存利润（`open_household_saving_eq`）。

### 3.6 信贷周期与政策干预

设杠杆 $\Lambda=L/E$。繁荣期按资本放贷 $\gamma E$，利差 $mL$ 留存；萧条期核销 $\delta L$，损失由资本吸收。

- `boom_loans_up`：$\gamma>0$ 时贷款扩张；
- `boom_leverage_up_iff`：繁荣期杠杆上升当且仅当 $\gamma E^2 > mL^2$；
- `bust_leverage_down` / `bust_leverage_up`：安全银行（$L<E$）核销后杠杆下降，过度杠杆银行（$L>E$）核销后杠杆反而上升——损失被杠杆放大；
- `creditStep` 按阈值 $\Lambda\le thr$ 在繁荣/萧条间切换；`creditPath_positive` 证明在资本覆盖条件下路径上贷款与权益始终为正；
- 政策干预：资本注入降低杠杆（`inject_lowers_leverage`），足够大的注资可把杠杆压回目标之下（`inject_can_restore`）并重启信贷（`rescue_restores_boom`）；逆周期资本缓冲 $\kappa$ 把放贷系数从 $\gamma$ 降到 $\gamma-\kappa$，$\kappa\ge\gamma$ 时信贷停止扩张（`buffer_stops_lending`）。

数值例：$L=E=100$、$\gamma=1/5$、$m=1/20$、$\delta=1/10$，一轮繁荣—萧条后杠杆由 1 升至 $36/31\approx1.16$。

### 3.7 准备金约束与货币政策传导

法定准备金率 $\rho$ 要求 $\rho(D+\Delta)\le R$。放贷创造存款，因此最大放贷能力为

$$
\Delta_{\max}=\frac{R}{\rho}-D.
$$

- `reserve_constraint_iff`：满足法定要求当且仅当放贷不超过能力；
- `capacity_after_lending`：每放贷 $\Delta$，能力恰好减少 $\Delta$——信贷扩张自我限制；
- `capacity_decreases_with_rho`：提高准备金率降低能力；
- `reserve_injection_raises_capacity`：央行注入 $\Delta R$，能力增加 $\Delta R/\rho$；
- `open_market_contraction`：公开市场回收准备金，能力下降。

### 3.8 浮动汇率

- `revalue_conserves_world`：汇率变动重估对外净资产的本币价值，世界净头寸仍为零；
- `clearingRate_unique`：给定两国存量 $X$（本币）、$Y$（外币），唯一出清汇率 $e^*=-X/Y$；
- `uip_holds`：无抛补利率平价 $e=e'\frac{1+i_f}{1+i_h}$；
- `home_rate_appreciates` / `foreign_rate_depreciates` / `expected_depreciation_raises_spot`：本国利率上升本币升值、外国利率上升本币贬值、预期未来汇率上升抬高即期汇率。

### 3.9 六部门集成模型与行为层

MACRO 用六部门（家庭、企业、银行、央行、政府、国外）× 五工具（存款、贷款、准备金、国债、对外资产）把前文模块串成一条仿真路径。直接复用并实例化：

- `macro_sectoral_balance`：家庭储蓄 = 企业借款 + 赤字 + 对外资产增加 − 银行留存利润；
- `macro_three_balances`：经常账户 = 私人净贷出 + 政府净贷出；
- `macro_deficit_financed`：赤字 = 家庭购债 + 银行购债 + 准备金增加；
- `macroPath_balanced`：路径上银行恒等式始终成立；
- `macro_world_zero`：六部门五工具存量矩阵列和为零，世界净值之和为零。

MACROB 在核算层上加入消费行为 $C=\alpha_1 YD+\alpha_2 D$，家庭储蓄决定存款，企业借款为残差。国债缺口

$$
Gap=rB+(G-T)
$$

满足 `macroB_billGap_step`：$Gap'=(1+r)Gap$，闭式解为

$$
Gap(n)=(1+r)^n Gap(0).
$$

缺口为零时沿路径永远为零（`macroB_gap_stays_zero`）；$r>0$ 时正、负缺口都逐期放大（`macroB_gap_grows`、`macroB_gap_more_negative`）。

### 3.10 冲击级脉冲响应

在 MACROB 上做三类外生冲击，观测国债缺口相对基线的偏离。设 $r>0$、冲击幅度 $\Delta>0$。

**一次性支出冲击**：冲击期把 $g$ 提高 $\Delta$，之后恢复。冲击期缺口增加 $r\Delta$，此后按 $1+r$ 放大：

$$
\text{effect}(n)=r\Delta(1+r)^n,\qquad n=0,1,2,\dots
$$

对应定理 `shock_effect`、`shock_effect_positive`、`shock_effect_grows`。

**一次性增税冲击**：冲击期把 $t$ 提高 $\Delta$，对称地降低缺口：

$$
\text{effect}(n)=-r\Delta(1+r)^n
$$

对应 `taxShock_effect`、`taxShock_effect_negative`。

**永久支出冲击**：每期都把 $g$ 提高 $\Delta$。债务差额递推 $D_{j+1}=(1+r)D_j+\Delta$，故

$$
\text{effect}(n)=\Delta\bigl((1+r)^n-1\bigr),
$$

对应 `permanentShock_effect`、`permanentShock_effect_positive`。$n\ge1$ 时永久冲击的累积效应严格大于一次性冲击。

数值验证（$\Delta=2,r=5\%$、基线缺口 $-0.5$）：一次性支出使缺口 $-0.425\to-0.44625$；增税使缺口 $-0.625\to-0.65625$；永久支出第 2 期相对基线 $+0.205$。`scripts/shock_scan.py` 用 `Fraction` 独立实现 10 期路径，与三条闭式解逐项相等。

### 3.11 Econlib 接口

Econlib（Daniel Lyng，v0.1.4-rc3，Apache-2.0）锁定 Lean/Mathlib `v4.29.0`，本项目使用 `v4.37.0-rc2`，无法直接作为 Lake 依赖。因此项目把与核算最相关的两个上游模块原样放入 `Econlib/`：

- `Econlib.Math.LinearAlgebra.AggregateFunctional`：正线性聚合与归一化聚合；
- `Econlib.Equilibrium.MarketClearing`：标量需求、供给、超额需求与 `ClearsMarket`。

桥接层 `Sfc/Bridge/Econlib.lean` 定义有限部门上的等权平均聚合 `sectorAverage`（`AggregateFunctional` 的实例），并证明：

- `bsheet_instrument_clears`：资产负债表每种工具的列和为零，故正头寸聚合（资产/需求）等于负头寸聚合（负债/供给），即 `Econlib.Equilibrium.ClearsMarket`；
- `tmatrix_flow_clears`：交易矩阵每个 flow 的行和为零，收支两腿在同一出清接口下相等；
- `sectorAverage_netWorth_zero`：封闭经济净值之和为零，等权聚合净值为零。

这里的“正头寸/负头寸”分解由 `assetPart`、`liabPart` 给出，满足 `assetPart x - liabPart x = x`；列和为零推出资产总和等于负债总和（`sum_asset_eq_sum_liab`）。这是一层**接口级**对接：它把 SFC 会计恒等式翻译成 Econlib 的市场出清语言，但不声称把 SFC 嵌入 Econlib 的偏好—一般均衡框架。待 Econlib 发布支持 Lean v4.37 的版本后，可删除本地副本，改为正常 `require`，桥接文件保持不变。

---

## 4. 验证方法

### 4.1 机器检查

所有定理由 Lean 内核检查。项目级审计确认 `Sfc/` 与本地引入的 `Econlib/` 中没有 `sorry`、`admit` 或自定义 `axiom`。`lake build` 通过即表示全部定义、定理与数值实例类型检查通过。

### 4.2 编译期语义测试

`Sfc/Tests.lean` 包含 97 个 `example`，用具体数值把定理“跑一遍”。测试不是运行期单元测试，而是编译期证明：若定理陈述与实际数值不符，编译失败。例如：

- SIM：稳态一步不动；非稳态产出一步回到 35；$D(0)=-5$、$D(1)=-5/2$；
- PC：$T=22=G+rB$ 时稳态一步不动；赤字情形货币与债券同步上升；
- 信贷：$L=E=100$、$\gamma=1/5$、$m=1/20$、$\delta=1/10$，杠杆 $1\to36/31$；
- 冲击：一次性支出、增税、永久支出的缺口路径与脉冲响应；
- Econlib 接口：两部门两工具 $[5,-2;-5,2]$ 的资产/负债聚合相等，等权平均 $(1,3)\mapsto2$。

### 4.3 独立数值交叉验证

三套 Python 脚本用 `fractions.Fraction` 独立实现模型，与 Lean 闭式解逐项比对：

| 脚本 | 验证对象 | 方法 |
|:---|:---|:---|
| `simulate_macrob.py` | MACROB 长路径缺口、银行恒等式 | 10 期逐期计算，与 $(1+r)^n Gap(0)$ 比对 |
| `sensitivity_scan.py` | 利率、税率、支出、消费倾向的比较静态 | 参数扫描，与 Lean 单调性定理比对 |
| `shock_scan.py` | 一次性支出、增税、永久支出的脉冲响应 | 10 期路径，与三条闭式解逐项断言相等 |

这种做法把“定理是否正确”与“形式化是否忠实于经济模型”分开检查：Lean 保证推导无误，独立实现保证模型含义没有被形式化偷换。

### 4.4 边界审计与持续集成

`EDGE` 模块专门检查退化参数：$\lambda=0/1$、$\rho=0$、$r=0$、$\alpha_1=1$。这些情形往往触发 Lean 的除以零约定或使经济含义退化，必须显式排除或给出退化结论。仓库包含 GitHub Actions 工作流（`.github/workflows/lean.yml`），配置为在 push 时执行 `lake build` 并复查审计；本报告的构建与审计均在本机完成。

---

## 5. 工程实现

### 5.1 代码统计

| 指标 | 数值 |
|:---|:---|
| 项目自身 Lean 文件 | 20 |
| 项目自身代码行数 | 2,561 |
| 定理/引理 | 147 |
| 定义/结构 | 123 |
| 编译期数值实例 | 97 |
| 本地引入 Econlib 文件 | 3（含根导入文件） |

统计范围为 `Sfc/` 目录；不包含 Mathlib 与 Econlib 上游代码。

### 5.2 依赖与构建

- Lean `v4.37.0-rc2`，Mathlib 以本地路径依赖（`C:/lean-tools/mathlib4`）；
- 只按需导入 Mathlib 子模块，避免在 4 GB 内存机器上 `import Mathlib` 导致内存耗尽；
- 本地引入的 Econlib 子集作为独立 `lean_lib Econlib` 构建，主库 `Sfc` 通过桥接模块依赖它；
- 构建命令：

```powershell
$env:Path = "C:\lean-tools\mingit\cmd;C:\lean-tools\elan-home\bin;" + $env:Path
$env:ELAN_HOME = "C:\lean-tools\elan-home"
Set-Location C:\Users\Administrator\workspaces\sfc-lean
lake build
```

### 5.3 许可与上游归属

Econlib 子集按 Apache-2.0 引入，`Econlib/LICENSE` 保留上游许可证，`Econlib/README.md` 记录上游仓库、提交 `d7bd9477476cade1c6695c8891746048ceddc52f`、版本与升级路径。两个 Lean 源文件与上游逐字节一致（已用 SHA-256 校验）。项目自身代码的许可状态需在正式发布前确定。

### 5.4 可复现性

复现实验只需三步：

1. 按 `README.md` 配置 Lean/elan 与本地 Mathlib；
2. `lake build` 通过全量检查；
3. 运行 `python scripts/simulate_macrob.py`、`sensitivity_scan.py`、`shock_scan.py`，三套脚本均以断言结束，失败即报错。

---

## 6. 局限与后续工作

**当前局限**

1. 无预期、不确定性与金融摩擦；行为方程是简化形式。
2. 银行、开放经济、信贷周期等是模块化扩展，尚未汇入单一一般均衡闭环；模块之间的接口是核算恒等式，而非最优化问题的耦合。
3. 稳定性结论主要针对债券/债务缺口；货币存量的收敛未单独列定理。
4. 退化参数虽已审计，但未覆盖所有边界组合。
5. Econlib 对接目前只覆盖聚合与市场出清两个模块，且受 Lean v4.29 与 v4.37 的版本差限制；尚未使用其偏好、博弈与一般均衡存在性结果。
6. 尚未用现实数据校准；数值例主要用于语义验证，不是预测。
7. CI 工作流目前依赖本机 Mathlib 路径；迁移到托管 CI 需要改为 git 依赖或配置缓存，本报告的构建验证以本机 `lake build` 为准。

**后续路线**

1. **英文全文与 arXiv 版本**：当前报告为中文技术报告；arXiv 投稿需要英文全文、完整参考文献与排版。
2. **Econlib 深度对接**：待上游升级到 Lean v4.37 后改为 Lake 依赖，并接入 `MeasureEconomy`、`WalrasianEquilibrium` 等更高层接口。
3. **一般均衡闭环**：把 SFC 的部门会计与最优化行为、市场出清统一到一个可证明的闭环模型中。
4. **数据校准与政策实验**：在保持核算内核不变的前提下，引入校准参数与情景分析。
5. **文档与教程**：为每个模块补充“经济含义—形式化陈述—数值例”的三段式文档。

---

## 7. 结论

sfc-lean 展示了把 SFC 宏观模型写成机器可检查定理的可行路径：核算层提供可复用的会计地基，行为层与动态层在其上组合，冲击级测试与独立数值实现交叉验证模型含义，Econlib 接口把 SFC 的“账”翻译成市场出清语言。当前版本不是完整的一般均衡模型，而是一套可审计、可组合、可扩展的 SFC 形式化内核。它的价值在于：当模型变大、假设变多时，会计一致性不再依赖人的耐心，而由编译器保证。

---

## 参考文献

1. Wynne Godley and Marc Lavoie. *Monetary Economics: An Integrated Approach to Credit, Money, Income, Production and Wealth*. Palgrave Macmillan, 2007; 2nd ed., 2012.
2. Michalis Nikiforos and Gennaro Zezza. “Stock-flow consistent macroeconomic models: A survey.” *Journal of Economic Surveys*, 31(5):1204–1239, 2017.
3. Leonardo de Moura and Sebastian Ullrich. “The Lean 4 theorem prover and programming language.” In *Automated Deduction – CADE 28*, 2021.
4. The Mathlib Community. “The Lean mathematical library.” In *Proceedings of the 9th ACM SIGPLAN International Conference on Certified Programs and Proofs (CPP 2020)*, 2020.
5. Daniel Lyng. *Econlib: A Formal Library for Economic and Political Theory*. 2026. Repository: <https://github.com/danlyng/Econlib>; paper: <https://lean4.party/econlib.pdf>.
6. Lean 4 documentation: <https://lean-lang.org/>; Mathlib: <https://leanprover-community.github.io/>.

---

## 附录 A：主要定理索引

| 模块 | 代表定理 |
|:---|:---|
| `Basic` | `total_net_worth_zero`、`closing_balanced`、`total_net_lending_zero` |
| `SIM` | `steady_iff`、`simGap_pow`、`simGap_tendsto_zero` |
| `PC` | `pcSteady_iff`、`pcStep_b_eq`、`pcBGap_path`、`pcBGap_tendsto_zero` |
| `Rule` | `ruleGap_path`、`ruleGap_tendsto_zero`、`ruleGap_one_step_zero` |
| `OPEN` | `open_three_balances`、`open_world_balanced` |
| `NFA` | `nfaPath_mirror`、`exchange_adjusted_mirror` |
| `BANK` | `bank_world_balanced`、`lend_balanced`、`lend_creates_deposits` |
| `BANKPC` | `sectoral_balance_with_banks`、`applyFlows_balanced` |
| `OPENBANK` | `open_household_saving_eq`、`openApplyFlows_balanced` |
| `CREDIT` | `boom_leverage_up_iff`、`bust_leverage_down`、`bust_leverage_up`、`creditPath_positive` |
| `RESERVE` | `reserve_constraint_iff`、`capacity_after_lending`、`reserve_injection_raises_capacity` |
| `FLOAT` | `revalue_conserves_world`、`clearingRate_unique`、`uip_holds` |
| `MACRO` | `macro_sectoral_balance`、`macro_three_balances`、`macro_world_zero`、`macroPath_balanced` |
| `MACROB` | `macroB_gap_pow`、`shock_effect`、`taxShock_effect`、`permanentShock_effect` |
| `EDGE` | `pc_bills_const_of_lambda_zero`、`capacity_of_rho_zero`、`alpha1_one_degeneracy` |
| `SENS` | `steady_bills_up_with_tax`、`steady_bills_down_with_spending`、`consumption_increases_with_mpc` |
| `INTERBANK` | `corridor_bounds`、`transfer_total`、`last_resort_fills_gap` |
| `Bridge/Econlib` | `bsheet_instrument_clears`、`tmatrix_flow_clears`、`sectorAverage_netWorth_zero` |

## 附录 B：冲击脉冲响应数值表

参数：$r=5\%$，$\Delta=2$，基线缺口 $Gap(0)=-0.5$。

| 期数 $n$ | 一次性支出 | 一次性增税 | 永久支出 |
|:---:|:---:|:---:|:---:|
| 1 | $0.1$ | $-0.1$ | $0.1$ |
| 2 | $0.105$ | $-0.105$ | $0.205$ |
| 3 | $0.11025$ | $-0.11025$ | $0.31525$ |
| 4 | $0.1157625$ | $-0.1157625$ | $0.4310125$ |

一次性支出/增税的效应按 $(1+r)^n$ 放大；永久支出的累积效应为 $\Delta((1+r)^n-1)$，从第 2 期起严格大于一次性冲击。表中数值与 `Sfc/Tests.lean` 及 `scripts/shock_scan.py` 的输出一致。
