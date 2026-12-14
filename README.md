# Mandai 门票比价器

输入同行人身份（本地居民 / 游客、年龄）、想去的园区（必去 / 随意 / 不去）、具体游玩日期和持有的卡，自动找总价最低的买法，排好每天去哪，并给出分渠道的下单清单。

线上版本（GitHub Pages，推送到 main 后自动部署）：https://cuijie12358.github.io/mandai-ticket-planner/

## 文件
| 文件 | 作用 |
|---|---|
| `index.html` | 页面骨架和样式 |
| `app.js` | 计算和渲染逻辑 |
| `prices.json` | **所有价格和规则**：园区票价、合作卡折扣及有效期、套票、OTA 默认价、新加坡公共假期、渠道说明 |

页面每次打开都会重新拉取 `prices.json`（`cache: no-store`）再计算。调价只改 JSON，不用动代码。

## 本地运行
浏览器直接双击打开会读不到 JSON，需要起一个本地服务：

```bash
cd ~/my_projects_LLM/mandai_ticket_planner
python3 -m http.server   # 然后访问 http://localhost:8000
```

## 更新价格
1. 改 `prices.json`，同时更新 `updatedAt`。
2. 提交并推送到 main，GitHub Pages 约 1 分钟后生效。
3. 每周一新加坡时间 9:00 有云端定时任务自动核对官方价格并提交（见 claude.ai/code/routines）。

## 覆盖的渠道
- Mandai 官网单园票：本地居民价（平日 / 周末及公共假期）、游客价
- 合作门户折扣：POSB Everyday、PAssion POSB 借记卡、Trust+、NTUC、JCB、SAFRA、HomeTeamNS、PAssion 卡
- AIA 客户专享（AIA+ App）：雨林 7 折，至 2026-12-31，默认不勾选
- 新航 KrisFlyer 专享（Pelago）：单园 75 折（雨林 / 动物园 / 飞禽 / 河川），6 园 5 日套票减 S$10 / S$5
- Destination Pass：2 园 1 日、6 园 1 日、6 园 5 日
- 本地居民专享 2 园套票（WildPass，固定 5 种组合）
- OTA：单园票、Klook / KKday 任选 2 园、Klook Singapore Wildlife Pass（4 选 3，不含雨林）

## 算法
1. 枚举「必去 ∪ 随意园区的任意子集」。
2. 对每个组合，枚举把园区分到所选日期上的所有方式（每天 ≤2 个白天园 + 夜间动物园）。价格规则相同的日期合并为一类，减少重复计算。
3. 每个日期按 `prices.json` 判断：周末 / 公共假期 → 本地高峰价；公共假期及前夕 → 合作折扣不可用；周一至周四限定；各渠道有效期。
4. 每人把「各园单票最低渠道」和所有适用套票当作候选，用位掩码 DP 做精确覆盖取最低；1 日套票内的园必须同一天。
5. NTUC 每人限购 4 张，超出时让节省最少的人改用次优渠道。

## 未核实的假设
- JCB / SAFRA / HomeTeamNS 可用日官网未写明，按周一至周四保守计算。
- 合作门户和新航折扣以游客标准价为基数（依据 2025 年实际成交价推断）；新航专享能否替同行一起买未写明。
- Klook Wildlife Pass 成人 S$93.99 来自搜索结果，儿童价按 75% 估算；OTA 任选 2 园默认按官网 S$88。
- 折扣有效期按入园日期判断（官方部分条款按购买日期）。

## 待人工确认
- ~~2026-10-05：每周核对时 mandai.com、pelago.com、mom.gov.sg 均被执行环境网络代理拦截（EGRESS_BLOCKED），curl 也失败；仅 WebSearch 得到第三方摘要（动物园本地价 S$27.20–33.60、游客成人 S$48 等，与 JSON 不一致，但来源非官方且可能是旧数据），故未修改任何数值，updatedAt 也未更新（本周未能核对）。需人工在官网复核全部价格、合作卡有效期、新航专享与 2027 年后公共假期。~~ **已解决**：放开云端环境网络后，同日重跑已用官网核对，数值无误。
- 2026-10-05：本周官网已可访问并核对，单园票价、Destination Pass、本地 2 园套票、合作卡折扣与有效期、新航专享、MOM 公共假期均与 JSON 一致，无数值改动。MOM 页面尚无 2028 年假期。OTA 价格（Klook/KKday/Trip.com）未能取得明确当前价，保持原值。
- 2026-10-05：官网促销页出现 AIA 保单持有人 7 折（S$38.50，原价 S$55，雨林；2026-09-01 至 2026-12-31，经 AIA+ app），仅限保单持有人。**已处理**：2026-10-05 按用户确认加入为默认不勾选的选项（cards.aia）。另有雨林开业特惠 S$50（本地居民/WildPass，期限未写明），与现有本地价一致，无需改动。
- 2026-10-12：每周核对完成，官网单园票价、Destination Pass、本地 2 园套票、合作卡折扣与有效期、AIA、新航专享（Pelago）、MOM 公共假期均与 JSON 一致，无数值改动。MOM 页面仍无 2028 年假期。OTA 价格未取得明确当前价，保持原值。促销页另见 Local Student Rates（从 S$20，新加坡学生凭学生证）、Mastercard 早餐优惠等，未纳入 JSON，待人工确认是否需要加入。
- 2026-10-19：每周核对完成，官网单园票价、Destination Pass、本地 2 园套票、合作卡折扣与有效期、AIA、新航专享（Pelago）、MOM 公共假期均与 JSON 一致，无数值改动。MOM 页面仍无 2028 年假期。OTA 价格未取得明确当前价，保持原值。
- 2026-10-26：每周核对完成。官网 Destination Pass 涨价：2 园 1 日 S$88/60 → S$98/70；6 园 1 日 S$118/90 → S$128/100；6 园 5 日 S$158/110 → S$168/120（multi-attractions 与 promotions 两页一致）；新航 6 园 5 日按「减 S$10/S$5」同步为 S$158/115（Pelago 页未列基础价，为推算）。其余单园票价、本地 2 园套票、合作卡、AIA、新航折扣率、MOM 假期均一致；仍无 2028 年假期。OTA 价格（含 otaFlex2 默认 S$88/60，Klook/KKday 转售价可能随官网上调）未取得明确当前价，保持原值，待人工确认。
- 2026-11-02：每周核对完成，官网单园票价、Destination Pass（S$98/70、128/100、168/120）、本地 2 园套票、合作卡折扣与有效期、AIA、新航专享（Pelago）、MOM 公共假期均与 JSON 一致，无数值改动。MOM 页面仍无 2028 年假期。OTA 价格未取得明确当前价，保持原值（otaFlex2 默认 S$88/60 仍待人工确认）。促销页新见「Singapore Zoo 门票+Breakfast in the Wild 套餐（工作日，最高 8 折）」「Local Student Rates 从 S$20」，未纳入 JSON，待人工确认。
- 2026-11-09：每周核对完成，官网单园票价、Destination Pass（S$98/70、128/100、168/120）、本地 2 园套票、合作卡折扣与有效期、AIA、新航专享（Pelago）、MOM 公共假期均与 JSON 一致，无数值改动。MOM 页面仍无 2028 年假期。OTA 价格未取得明确当前价，保持原值（otaFlex2 默认 S$88/60 仍待人工确认）。促销页另见 Local Student Rates（从 S$20）、Breakfast in the Wild 套餐、Mastercard 早餐优惠，未纳入 JSON，待人工确认。
- 2026-11-16：每周核对完成，官网单园票价、Destination Pass（S$98/70、128/100、168/120）、本地 2 园套票、合作卡折扣与有效期、AIA、新航专享（Pelago）、MOM 公共假期均与 JSON 一致，无数值改动。MOM 页面仍无 2028 年假期。OTA 价格未取得明确当前价，保持原值（otaFlex2 默认 S$88/60 仍待人工确认）。促销页另见 Local Student Rates（从 S$20）、Breakfast in the Wild 套餐、Mastercard 早餐优惠，未纳入 JSON，待人工确认。
- 2026-11-23：每周核对完成，官网单园票价、Destination Pass（S$98/70、128/100、168/120）、本地 2 园套票、合作卡折扣与有效期、AIA、新航专享（Pelago）、MOM 公共假期均与 JSON 一致，无数值改动。MOM 页面仍无 2028 年假期。OTA 价格未取得明确当前价，保持原值（otaFlex2 默认 S$88/60 仍待人工确认）。促销页另见 Local Student Rates（从 S$20）、Breakfast in the Wild 套餐、Mastercard 早餐优惠、Bird Paradise 祖父母节特惠（2026-11-21 至 29，限时），未纳入 JSON，待人工确认。
- 2026-11-30：每周核对完成，官网单园票价、Destination Pass（S$98/70、128/100、168/120）、本地 2 园套票、合作卡折扣与有效期、AIA、新航专享（Pelago）、MOM 公共假期均与 JSON 一致，无数值改动。MOM 页面仍无 2028 年假期。OTA 价格未取得明确当前价，保持原值（otaFlex2 默认 S$88/60 仍待人工确认）。促销页另见 Local Student Rates（从 S$20）、Breakfast in the Wild 套餐（工作日，最高 8 折）、Mastercard 早餐优惠，未纳入 JSON，待人工确认。AIA 促销 2026-12-31 到期，下周起需留意是否延期。
- 2026-12-07：每周核对完成，官网单园票价、Destination Pass（S$98/70、128/100、168/120）、本地 2 园套票、合作卡折扣与有效期、AIA、新航专享（Pelago）、MOM 公共假期均与 JSON 一致，无数值改动。MOM 页面仍无 2028 年假期。OTA 价格未取得明确当前价，保持原值（otaFlex2 默认 S$88/60 仍待人工确认）。促销页新见「Celebrate Wildly 节庆 9 折（代码 MWR10OFF，河川/雨林，本地居民，12/4–12/10 售卖）」属短期促销，未纳入 JSON；另有 Local Student Rates、Breakfast in the Wild 等，待人工确认。POSB/PAssion POSB 与 AIA 均 2026-12-31 到期，官网暂无延期信息，下周起留意。
- 2026-12-14：每周核对完成，官网单园票价、Destination Pass（S$98/70、128/100、168/120）、本地 2 园套票、合作卡折扣与有效期均与 JSON 一致，无数值改动。促销页（tickets-and-passes/promotions.html）本周返回 404，AIA 专享与新航 Pelago 页（429/无明细）未能重新核实，保持原值；MOM 假期页可打开，未见新增。OTA 价格未取得明确当前价，保持原值。POSB/PAssion POSB 与 AIA 均 2026-12-31 到期，官网暂无延期信息（合作页 POSB 仍写 1 Jan – 31 Dec 2026），下周起留意。
