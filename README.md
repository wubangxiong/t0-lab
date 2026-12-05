# AI 做T策略生成与回测系统 (T0 Trading System)

让 **DeepSeek 自动生成量化做T策略**，再用本地回测引擎验证其稳定性，按「收益 / 胜率 / 盈亏比 / 回撤」综合打分排序。**纯前端、单文件、零后端**，下载即可运行。

## 一、功能特性

- **AI 生成策略**：接入 DeepSeek 大模型，自动生成 10 个多样化的日内做T策略（均线 / 动量 / 超跌反弹 / 突破 / 量价 / 波动率 / 布林带 / MACD / RSI 等组合），不再局限于手写固定策略。
- **安全可校验的 DSL**：AI 输出严格的策略定义 JSON（指标 + 操作符 + 条件），本地引擎只允许白名单内的指标与操作符，**AI 生成的代码不会被执行，只有结构化规则被解释**。
- **1 分钟 K 线**：腾讯免费行情接口 `ifzq.gtimg.cn`，单次约 800 根（约 3~4 个交易日）。
- **本地确定性回测**：单笔循环、日内收盘前强制平仓、止盈 / 止损 / 信号 / 超时 / 收盘离场、扣除手续费。
- **稳定盈利排序**：综合「总收益、胜率、盈亏比、最大回撤」打分，自动排名。
- **可视化**：1 分钟 K 线 + 买卖信号标注 + 交易明细。
- **内置示例策略**：没有 API Key 也能先用 5 个示例策略体验回测流程。

## 二、快速运行

### 方式 1：直接双击
双击 `index.html`，用 Chrome / Edge 打开。

### 方式 2：本地服务器（推荐）
```bash
python -m http.server 8000
```
浏览器打开 http://localhost:8000

## 三、使用步骤

1. 顶部输入股票代码（如 `600036`），点击「获取数据」加载 1 分钟 K 线。
2. 点击「⚙ API设置」填入你自己的 DeepSeek Key（本机 localStorage 保存，不联网上传）。
3. 点击「AI生成策略」：DeepSeek 生成 10 个策略并自动回测验证。
4. 右侧排名表按稳定盈利综合分排序，点击任意一行查看 K 线信号与交易明细。
5. 没有 Key 时，可直接点「批量回测」用内置示例策略体验。

## 四、配置你的 DeepSeek API Key（AI 功能必需）

本项目**不内置任何 Key**，需要你填写自己的：

1. 打开 <https://platform.deepseek.com> 注册并创建 API Key（格式 `sk-...`）
2. 点击页面顶部「⚙ API设置」，粘贴 Key，点击「保存」
3. Key 仅保存在本机浏览器 localStorage，不会上传到任何服务器

## 五、策略 DSL 说明（AI 输出格式）

每个策略是一个 JSON 对象：

```json
{
  "name": "均线金叉做多",
  "logic": "快线金叉慢线做多，死叉离场",
  "entry": [ {"left": {"ind":"sma","args":[5]}, "op":"cross_above", "right": {"ind":"sma","args":[20]}} ],
  "exit":  [ {"left": {"ind":"sma","args":[5]}, "op":"cross_below", "right": {"ind":"sma","args":[20]}} ],
  "takeProfitPct": 0.8,
  "stopLossPct": 0.5,
  "maxHoldBars": 60
}
```

- `entry` 多个条件需**全部满足**（AND）才买入；`exit` **任一满足**（OR）即离场。
- 可用指标（白名单）：`close/open/high/low/volume`、`sma/ema/rsi/macd_line/macd_hist/atr/boll_upper/boll_mid/boll_lower/highest/lowest/prev_high/prev_low/roc/vol_ratio`。
- 操作符：`>`、`<`、`>=`、`<=`、`==`、`cross_above`、`cross_below`。

## 六、数据源说明

- 接口：腾讯 `ifzq.gtimg.cn/appstock/app/kline/mkline`（支持 CORS，浏览器可直接调用）。
- 免费接口单次约 800 根 1 分钟线，**不支持再往前翻页**。
- 若需更长历史，可考虑：每日自动拉取存 localStorage 累积，或接入付费数据源。

## 七、免责声明

本工具仅供量化研究学习，回测结果基于历史数据，**不构成任何投资建议**。历史表现不代表未来收益，股市有风险，入市需谨慎。

## 八、联系作者

- 微信：扫码（见网页内「📈 专业机构」弹窗）
- 二维码文件：`wechat-qr.png`
