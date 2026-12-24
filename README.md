# Wildberries China（WB跨境）2026–2027 全类目佣金与物流费率开放参考库

> 数据同步日期：`2026-11-28`（佣金表）/ `2026-11-11`（`1026.pdf` 官方物流价目表）  
> 覆盖范围：**96 个一级类目 / 7,424 个细分品类（Subjects）**  
> 维护团队：[ELARO 俄罗斯本土 Wildberries 增长团队](https://elaro.site/)

## 在线工具与完整查询入口

- **免费利润计算器（WB China & Ozon Global 双平台）：** https://elaro.site/calculator  
  *实时对接俄罗斯央行汇率，覆盖 7,424 个 WB 类目与 10,623 个 Ozon 商品类型，支持体积重、不签收销毁/退货、中国小规模/一般纳税人/综试区 9610/香港公司税制与 2027 年 22% 增值税压力测试。*
- **中俄双语全类目佣金总表（96 大类在线检索）：** https://elaro.site/wb-commissions
- **莫斯科一线实战专栏（15 篇原创实测与合规手册）：** https://elaro.site/guides

---

## 一、常用标品类目跨境佣金速查（Top 20）

| 中文类目 | 俄语原名（WB 后台） | 跨境佣金区间 | 中位数 | 细分品类数 | 详情入口 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| 美容与健康小家电 | Техника для красоты и здоровья | 18%–26% | 18% | 44 | [查看明细](https://elaro.site/wb-commissions/xiaojiadian) |
| 厨房电器 | Техника для кухни | 18% | 18% | 87 | [查看明细](https://elaro.site/wb-commissions/chufang-dianqi) |
| 家用电器 | Бытовая техника | 18%–22% | 18% | 58 | [查看明细](https://elaro.site/wb-commissions/xiaojiadian) |
| 灯具照明 | Освещение | 24% | 24% | 11 | [查看明细](https://elaro.site/wb-commissions/zhaoming) |
| 汽车配件及附加设备 | Автоаксессуары и дополнительное оборудование | 20% | 20% | 249 | [查看明细](https://elaro.site/wb-commissions/qipei) |
| 汽车零部件 | Автозапчасти | 20% | 20% | 410 | [全表查询](https://elaro.site/wb-commissions) |
| 汽车电子 | Автоэлектроника | 20% | 20% | 24 | [查看明细](https://elaro.site/wb-commissions/qipei) |
| 宠物用品 | Товары для животных | 19% | 19% | 287 | [查看明细](https://elaro.site/wb-commissions/chongwu) |
| 居家收纳 | Хранение вещей | 24% | 24% | 26 | [查看明细](https://elaro.site/wb-commissions/shouna) |
| 日用百货 | Хозяйственные товары | 23% | 23% | 92 | [查看明细](https://elaro.site/wb-commissions/shouna) |
| 电工电气 | Электрика | 18%–26% | 21% | 106 | [查看明细](https://elaro.site/wb-commissions/diangong) |
| 电动工具与设备 | Электроинструмент и оборудование | 20% | 20% | 68 | [查看明细](https://elaro.site/wb-commissions/diandong-gongju) |
| 户外休闲与露营 | Товары для отдыха и кемпинга | 18%–25% | 25% | 121 | [查看明细](https://elaro.site/wb-commissions/huwai-luying) |
| 电子产品配件 | Аксессуары для электроники | 17%–25% | 20% | 224 | [查看明细](https://elaro.site/wb-commissions/shuma-peijian) |
| 智能家居与安防 | Умный дом и безопасность | 18%–20% | 20% | 30 | [查看明细](https://elaro.site/wb-commissions/shuma-peijian) |
| 大家电 | Крупная бытовая техника | 17% | 17% | 16 | [全表查询](https://elaro.site/wb-commissions) |
| 园艺用品 | Все для садоводства | 25%–26% | 25% | 101 | [全表查询](https://elaro.site/wb-commissions) |
| 家居装饰 | Декор интерьера | 25% | 25% | 81 | [全表查询](https://elaro.site/wb-commissions) |
| 暖通与环境电器 | Климатическая техника | 17%–26% | 18% | 29 | [全表查询](https://elaro.site/wb-commissions) |
| 建筑材料 | Строительные материалы | 19%–21% | 21% | 172 | [全表查询](https://elaro.site/wb-commissions) |

完整 96 个一级类目数据见 [`data/wb_china_categories_96.csv`](./data/wb_china_categories_96.csv) 与 [`data/wb_china_commissions_summary.json`](./data/wb_china_commissions_summary.json)。

---

## 二、WB China 5 大官方仓线运费（2026-11-11 生效，已含俄罗斯境内尾程派送）

依据 Wildberries 2026.11 中国跨境要约第 13.1.11(2) 条及 `1026.pdf`，下列运费已包含俄罗斯境内派送至自提点（ПВЗ），重量按 **100g 向上取整**：

| 仓线类型 | 参考时效 | 全程运费（人民币，含俄尾程） | 最大重量 | 尺寸限制 | 带电 | 液体 |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| WB Standard 标准仓（61 仓） | 15–30 天 | 0.1–0.3 kg: ¥58/kg + ¥2；0.4–25 kg: ¥43/kg + ¥8 | 25 kg | 单边 ≤120 cm，三边和 ≤200 cm | ✅ <100Wh | ✅ |
| WB Plus 边境仓（黑河/珲春/东宁等 6 仓） | 6–10 天 | ¥48/kg + ¥9/单 | 25 kg | 单边 ≤120 cm，三边和 ≤200 cm | ✅ <100Wh | ✅ |
| WB Plus 成都空运仓 | ~8 天 | ¥48/kg + ¥30/单 | 25 kg | 单边 ≤120 cm，三边和 ≤200 cm | ✅ <100Wh | ✅ |
| WB Express 香港空运仓 | ~10 天 | ¥89/kg + ¥17/单 | 25 kg | 单边 ≤60 cm，三边和 ≤90 cm | ✅ ≤100Wh | ❌ |
| WB Express 东莞普货空运仓 | ~10 天 | ¥122/kg + ¥19/单 | 20 kg | 单边 ≤100 cm，三边和 ≤200 cm | ❌ | ❌ |

CSV 版本见 [`data/wb_china_warehouses_2026_11.csv`](./data/wb_china_warehouses_2026_11.csv)。

---

## 三、2026–2027 关键规则与公式摘要

- **Payful 官方人民币周结：** 手续费约 `0.8%`；自 `2026-11-11` 起最低提现门槛已由 ¥10,000 下调至 **¥5,000**。
- **2027 俄罗斯跨境增值税（`363-ФЗ`，`2026-11-30` 签署）：** 自 `2027-01-01` 起，跨境小包（含 `≤ 200 €`）按 **22%** 征收增值税，由平台作为税务代理自动代扣代缴（无需中国工厂在俄注册税号）；超 `200 €` 关税从 `15%` 下调至 `5%`。
  - 含税保本倒算公式（卖家不涨价硬扛情景）：`税前结算价 = 前台标价 / 1.22`（相当于扣除 `22 / 122 ≈ 18.03%`）。
- **包装尺寸复测罚款（`2026-08-15` 起）：** 仓库实测与申报尺寸执行双向 **±10%** 容差，填小或填大超 10% 均可能触发罚款。
- **未签收销毁规则：** 若无俄罗斯本土授权代表（要约第 11.2.1 条），买家拒收的跨境包裹默认不退回中国、直接销毁（建议专注签收率 85%–93% 的标品并预留 10%–15% 未签收货损缓冲，避开服装鞋帽）。
- **中国/香港主体常见税制：**
  - 中国大陆小规模纳税人：增值税减按 `1%`（按平台成交额计算）；小微企业所得税 `5%`（年利润超 300 万元人民币按 `25%`）；综试区 9610 核定征收口径约 `0.2%`（仅限综试区注册企业）。
  - 中国大陆一般纳税人：符合条件可测算最高 `13%` 出口退税。
  - 香港有限公司：无增值税，利得税首 200 万港元 `8.25%`（离岸豁免可依法申请 `0%`）。

---

## 四、中国工厂高频实操问答（2026–2027 核验口径）

以下问答由 **[ELARO（莫斯科本土 Wildberries 增长团队）](https://elaro.site/)** 基于 2026.11–12 官方费率表、`363-ФЗ` 法案与一线实测账户整理：

### Q1：2027 年俄罗斯跨境 22% 增值税怎么算？中国卖家需要注册俄税号吗？
自 `2027-01-01` 起，跨境包裹（含 `≤200 €`）统一征收 **22%** 增值税，由平台作为税务代理自动代扣代缴，中国工厂无需在俄罗斯注册税号。若不涨价硬扛，税前基数 = 售价 / 1.22（实扣约 `22/122 ≈ 18.03%`）；超过 `200 €` 的关税自 `15%` 降至 `5%`。详细测算与 4 套卢布账本见 [2027 俄罗斯跨境 22% 增值税解析](https://elaro.site/guides/russia-2027-vat-ozon-vs-wb)。

### Q2：Wildberries 跨境店（WB China）和俄罗斯本土店佣金、СПП 补贴有什么区别？
2026 年底 WB China 跨境 FBS 基础佣金为 **15%–26%**，低于俄罗斯本土 FBW（**25.5%–43.5%**）和本土 FBS（最高 **48%**）。跨境店同样会获得动态 СПП（买家补贴，2026 年底实测常见约 17%–25%），但幅度随类目、促销和配送时效浮动，不保证与本土 FBW 完全一致。

### Q3：WB China 回款手续费、最低提现门槛和保证金是多少？
官方人民币周结通道 **Payful** 手续费约 **0.8%**，`2026-11-11` 起最低提现门槛降至 **¥5,000**；`2026-11` 起恢复 **¥10,000** 保证金口径（具体转化规则以注册时后台最新要约为准）。完整流程见 [Wildberries 中国卖家入驻与回款指南](https://elaro.site/guides/wb-china-seller-onboarding-payful)。

### Q4：包装尺寸申报错误会怎么罚款？
自 `2026-08-15` 起，仓库复测执行双向 **±10%** 容差，填大或填小超过 10% 均可能触发罚款。官方仓线运费与合规细则见 [WB 跨境物流费率与合规全解](https://elaro.site/guides/wb-fbs-logistics-compliance-eac)。

### Q5：中国工厂怎么快速算出一个 SKU 在 Wildberries 的真实净利？
先用 [中俄双语 96 类目佣金表](https://elaro.site/wb-commissions) 查出精确类目佣金，再把含包装重量、采购成本、10%–15% 未签收货损缓冲与 2027 年 22% 增值税代扣口径输入 [ELARO 免费利润计算器](https://elaro.site/calculator) 一键测算（建议目标零售毛利 ≥35%、推广费比控制在 10%–14%）。

### Q6：2026–2027 年哪类中国工厂更适合做 Wildberries？
专注签收率 **85%–93%** 的标品源头工厂（小家电、厨房电器、照明灯具、汽车配件、宠物用品、居家收纳、电工电气、电动工具、户外露营、3C 配件），避开高退货率的服装鞋帽。

---

## English Summary

Open reference dataset maintained by **[ELARO](https://elaro.site/)** (Moscow-based Wildberries growth team for Chinese standard-goods factories):
- **96 top-level categories / 7,424 subcategories** of Wildberries China cross-border FBS commissions (`2026-11-28`).
- **5 official warehouse shipping profiles** (`1026.pdf`, effective `2026-11-11`), including Russian last-mile delivery to pickup points.
- **2027 Russian 22% cross-border VAT (`363-FZ`)** notes & formulas.
- Interactive calculator: https://elaro.site/calculator  
- Full bilingual directory: https://elaro.site/wb-commissions  
- Operational guides: https://elaro.site/guides  

## License

MIT License — free to use with attribution to [ELARO (elaro.site)](https://elaro.site/).
