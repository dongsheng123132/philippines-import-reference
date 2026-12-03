# Philippines Import Reference / 菲律宾进口参考

中国 → 菲律宾进口的税费结构、官方查询入口与单证清单。给第一次发货到菲律宾的卖家/采购用。
Reference for importing into the Philippines: how duties and VAT are computed, where to check official rates, and what documents to prepare.

**维护方 / Maintained by:** [菲邦国际物流](https://www.phibong.com)（中国—菲律宾专线，DDP 双清包税到门）— 内容为公开信息整理，不构成报关建议。
**License:** CC BY 4.0

## 1. 税费怎么算（结构，不是具体税率）

```
关税 Duty        = CIF 价值 × 关税税率（按 HS 编码，0%–30% 不等）
增值税 VAT       = (CIF + 关税 + 消费税) × 12%
其他            = 报关行费用、港口费、仓储费、派送费
```

- **CIF** = 货值 + 国际运费 + 保险；
- **关税税率**取决于 HS 编码，同一大类不同细分也不同，必须按实际品名查；
- **增值税标准税率 12%**（菲律宾现行）；
- 部分商品有消费税（excise），如烟酒、燃油、汽车。

> 具体税额由清关行按申报品名、货值和税则核算，以菲律宾海关（BOC）最新政策为准。

## 2. 官方查询入口

| 用途 | 官方入口 |
|---|---|
| 菲律宾海关 BOC | <https://customs.gov.ph/> |
| 关税与 HS 编码（Tariff Commission） | <https://tariffcommission.gov.ph/> |
| BOC 税费估算器 | <https://customs.gov.ph/estimator/> |
| 投资署 PEZA（园区企业优惠） | <https://peza.gov.ph/> |
| 菲律宾统计局（PSA） | <https://psa.gov.ph/> |

## 3. 发货前要准备的资料

见 [`docs/checklist.md`](docs/checklist.md)：商业发票、装箱单、提单/空运单、原产地证（如需）、产品合规文件（视品类）。

## 4. 三个常见误区

1. **"双清包税"不等于"零税"**：税由服务方代缴并打包进报价，收货人签收时不再向海关付款，但税是存在的。
2. **低报货值风险高**：申报货值与实际差距过大容易查验、重新估价、罚款。
3. **HS 编码由品名决定，不由价格决定**：同一件商品换个说法可能落到不同税号，发货前先确认。

## 5. 文件

- [`docs/duty-vat-formula.md`](docs/duty-vat-formula.md) — 税费计算结构与示例
- [`docs/checklist.md`](docs/checklist.md) — 单证清单
