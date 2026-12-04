# Philippines Import Reference (EN / 中文)

Reference guide for importing commercial goods from China to the Philippines: customs duty & 12% VAT formula structure, official Philippine government lookup portals, required shipping documents, and common DDP pitfalls.

- **Maintained by:** [Phibong International Logistics (菲邦国际物流)](https://www.phibong.com/) (China–Philippines sea & air DDP door-to-door lane)
- **Companion tool:** [Free Online CBM & Chargeable Weight Calculator](https://www.phibong.com/tools/cbm-calculator/) · [MIT GitHub Repo](https://github.com/dongsheng123132/freight-chargeable-weight-calculator)
- **Last verified:** `2026-12-04` (official portal URLs verified; always confirm final tariff rates & excise applicability directly with the Philippine Bureau of Customs and your licensed customs broker)
- **License:** CC BY 4.0

---

## 1. Duty & VAT Structure (Formula Overview)

```text
Customs Duty = CIF Value × Applicable Tariff Rate (varies by HS / AHTN code)
Import VAT   = (CIF Value + Customs Duty + Excise Tax, if any) × 12%
Total Landed = Duty + Import VAT + Brokerage + Port / Handling + Local Delivery
```

- **CIF** = Cost of goods + International Freight + Insurance.
- **Standard Philippine Import VAT** = **12%** on the landed dutiable base (exemptions depend on product category and statutory rules).
- **Tariff rates** are determined strictly by the commodity's **AHTN / HS code**, not by informal product descriptions.

## 2. Official Philippine Government Portals (`last_verified: 2026-12-04`)

| Purpose | Official Portal |
|---|---|
| Bureau of Customs (BOC) | <https://customs.gov.ph/> |
| Tariff Commission (AHTN / HS Codes & Tariff Finder) | <https://tariffcommission.gov.ph/> |
| BOC Official Duty & Tax Estimator | <https://customs.gov.ph/estimator/> |
| Philippine Economic Zone Authority (PEZA) | <https://peza.gov.ph/> |
| Philippine Statistics Authority (PSA) | <https://psa.gov.ph/> |

## 3. Pre-Shipment Document Checklist

See [`docs/checklist.md`](docs/checklist.md) and [`docs/duty-vat-formula.md`](docs/duty-vat-formula.md):
- Commercial Invoice & Packing List (accurate item description, material, carton dimensions in cm, gross weight in kg)
- Bill of Lading (Sea) or Air Waybill (Air)
- Certificate of Origin (e.g., Form E under ACFTA when claiming preferential tariff rates)
- Product-specific regulatory clearances (e.g., FDA Philippines for food/cosmetics/medical, NTC for wireless devices, BPS/ICC for regulated electrical goods)

---

## 中文速查：中国发菲律宾进口税费与常见误区

1. **“DDP 双清包税”不等于“零税”**：出口报关、菲律宾进口清关与关税增值税由物流方打包代缴，收货人签收时不再向海关付款，但税费依然存在；普货、敏感货（带电/带磁/液体/化妆品等）税率与通道不同。
2. **低报货值风险高**：申报货值与市场价偏差过大容易触发海关查验、重新估价与滞港费。
3. **HS 编码由品名与材质决定**：发货前建议先核对装箱单尺寸毛重（可用 [CBM 与计费重计算器](https://www.phibong.com/tools/cbm-calculator/)），再向服务商确认门到门总价。
4. **开放航线目录参考**：[56Chat 中国→菲律宾航线目录与 6 家服务商中立对照](https://www.56chat.cn/lanes/china-to-philippines/)。
