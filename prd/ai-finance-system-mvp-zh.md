# 产品需求文档 — AI 辅助财务系统 MVP

**状态：** 草稿（待审核）
**版本：** v0.1
**日期：** 2026-03-03
**作者：** 自在

---

## 一、背景与目标

### 背景

链上资产管理面临一个长期未被解决的痛点：链上交易是客观的技术事实，但"这笔钱是什么"是财务层面的解释行为。现有工具要么停留在链上浏览器层面（只看数据，不做记账），要么过度自动化（AI 直接入账，无法审计）。两种极端都不适合真实的财务场景。

### 目标

构建一套 **AI 辅助记账系统**，而非 AI 全自动记账系统。

核心原则：**AI 是 Copilot，不是 Autopilot。**

- 数据采集自动化
- 规则能覆盖的交易自动归类
- 规则无法覆盖的交易由 AI 给出建议
- 所有入账操作需人工确认
- 全程保留审计轨迹

---

## 二、目标用户

- 有链上资产管理需求的机构财务/运营人员
- 管理链上国库的 DAO 团队
- 需要整理加密资产财务记录的个人投资者

---

## 三、MVP 范围

### 纳入范围

- 钱包地址管理（添加、标注、选择链）
- 历史交易抓取 + 增量同步
- 余额快照（定时）
- 交易标准化（统一跨链数据字段）
- 规则引擎（已知交易模式自动匹配）
- AI 分类与记账建议（规则未命中的交易）
- 人工审核工作流
- 确认后生成 journal 条目
- 基础 dashboard + 错误日志

### 暂不纳入（v1 之后再考虑）

- 多实体 / 多账簿
- 完整财务报表自动生成
- 自动税务处理
- 全自动对账闭环
- 自建链上节点或索引器
- 多币种会计政策引擎
- 用户自定义 AI 工作流
- 多链全覆盖（MVP 只做少数主链）

---

## 四、核心业务定义

### 4.1 官方交易类型

| 类型 | 含义 |
|------|------|
| `transfer_in` | 从外部地址收到代币 |
| `transfer_out` | 向外部地址发出代币 |
| `swap` | 代币兑换（DEX 或 CEX） |
| `fee` | 平台或协议手续费 |
| `gas_fee` | 链上 Gas 费 |
| `staking` | 代币质押锁仓 |
| `staking_reward` | 质押收益 |
| `bridge` | 跨链转账 |
| `deposit` | 代币存入协议 |
| `withdraw` | 从协议取回代币 |
| `internal_transfer` | 自有钱包之间转账 |

### 4.2 会计事件模型

| 交易类型 | 记账处理 |
|---------|---------|
| `transfer_in` | 资产增加 |
| `transfer_out` | 资产减少 |
| `swap` | 卖出资产减少 + 买入资产增加 + 费用支出 |
| `gas_fee` / `fee` | 费用支出 |
| `staking` | 资产重分类（流动 → 质押） |
| `staking_reward` | 收益确认（按收到时市值） |
| `bridge` | 资产重分类（链 A → 链 B） |
| `deposit` | 资产重分类（钱包 → 协议） |
| `withdraw` | 资产重分类（协议 → 钱包） |
| `internal_transfer` | 无损益影响，内部账户间转移 |

### 4.3 交易审核状态流转

```
raw_fetched → normalized → ai_suggested → human_confirmed → journal_posted
```

| 状态 | 说明 |
|------|------|
| `raw_fetched` | 原始链上数据已入库，未经处理 |
| `normalized` | 已转换为统一字段结构 |
| `ai_suggested` | AI 已输出分类及记账建议 |
| `human_confirmed` | 操作员已审核并确认（可修改） |
| `journal_posted` | 会计分录已生成，记录已关闭 |

### 4.4 AI 权限边界

**AI 允许做：**
- 交易类型分类建议
- 字段补全
- 一笔链上交易拆成多条会计事件（如 swap 拆 3 条）
- 科目建议（借方 / 贷方账户）
- 置信度评分 + 解释文本
- 对账异常提示
- 风险提示

**AI 禁止做：**
- 直接无审核过账
- 修改或删除已确认条目
- 接触钱包私钥或签名

---

## 五、数据结构（最小表集合）

系统数据分三层：

**原始层**
- `wallets` — 钱包地址、链、标签
- `raw_transactions` — 链上返回的原始 JSON
- `balances_snapshots` — 定时余额快照

**标准化层**
- `normalized_transactions` — 统一字段：金额、币种、方向、对手方、hash、时间
- `transaction_types` — 交易类型字典
- `price_snapshots` — 对应 block timestamp 的历史价格

**会计层**
- `ai_suggestions` — AI 建议记录
- `review_tasks` — 待审核队列
- `journals` — 日记账头
- `journal_lines` — 日记账行（借贷明细）

---

## 六、AI 输出格式（严格 JSON）

AI 输出必须是结构化 JSON，禁止自由格式长文本，便于系统解析和人工快速审核。

```json
{
  "transaction_type": "swap",
  "confidence": 0.94,
  "reason": "单笔 tx hash 内包含两个方向相反的 token transfer 事件，符合 DEX swap 模式。",
  "journal_suggestion": [
    {
      "line": 1,
      "account": "数字资产 — ETH",
      "direction": "credit",
      "amount": "1.5",
      "token": "ETH",
      "usd_value": "4521.00"
    },
    {
      "line": 2,
      "account": "数字资产 — USDC",
      "direction": "debit",
      "amount": "4500.00",
      "token": "USDC",
      "usd_value": "4500.00"
    },
    {
      "line": 3,
      "account": "交易费用",
      "direction": "debit",
      "amount": "0.002",
      "token": "ETH",
      "usd_value": "6.03"
    }
  ],
  "needs_human_review": true,
  "review_reason": "兑换价格与参考价格偏差超过 1%，请人工确认。"
}
```

---

## 七、功能模块清单

| 模块 | 功能要点 |
|------|---------|
| **模块 1：钱包管理** | 添加地址、选链（ETH/Base/Arbitrum/Polygon/Solana）、验证格式、添加标注 |
| **模块 2：交易抓取** | 拉历史交易、增量同步、去重、存原始数据 |
| **模块 3：余额快照** | 拉当前余额（原生 + token）、定时快照 |
| **模块 4：交易标准化** | 统一各链 API 返回格式为标准 schema |
| **模块 5：AI 分类建议** | 规则未命中的交易由 AI 分类 + 输出结构化建议 |
| **模块 6：审核台** | 待审核列表 / 查看原始数据 / 查看 AI 建议 / 一键确认或修改后确认 / 生成 journal |

---

## 八、技术栈

| 层级 | 工具 |
|------|------|
| 前端 | Next.js + Tailwind CSS |
| 托管 | Vercel（Hobby 免费） |
| 数据库 + Auth | Supabase（Free → Pro $25/月） |
| 链上数据 | Alchemy（免费 30M CU/月） |
| 价格数据 | CoinGecko Demo API（免费，1 万次/月） |
| AI | OpenAI API（按 token 计费） |
| 定时任务 | Supabase Edge Functions Cron 或 Vercel Cron |

**价格时间戳口径：** 统一使用 **block timestamp**，通过 CoinGecko 历史接口拉取对应时点价格。

---

## 九、成本估算

| 方案 | 适用场景 | 月成本 |
|------|---------|--------|
| **方案 A：极限省钱版** | 个人 demo，少量钱包，无 SLA | ~$5–20（仅 OpenAI 费用） |
| **方案 B：可对外演示版** | 稳定运行，可邀请外部体验 | ~$45–125/月 |

---

## 十、开发节奏（MVP 3 周）

**第 1 周**
- 项目初始化 + 登录
- 钱包管理
- 交易抓取 + 余额快照
- 原始数据入库

**第 2 周**
- 标准化层
- 规则引擎
- AI 分类 + 结构化输出

**第 3 周**
- 审核台 UI
- 确认生成 journal
- 基础 dashboard
- 错误日志

---

## 十一、待明确问题

- [ ] 目标会计准则：IFRS、US GAAP 还是不绑定准则？
- [ ] 质押收益：逐日计提还是收到时一次性确认？
- [ ] Internal transfer 识别方式：维护自有地址列表 + 规则匹配，还是 AI 辅助识别？
- [ ] 支持多用户 / 多组织，还是 MVP 阶段单用户？
- [ ] 产品名称是否确定为"Coco"？
