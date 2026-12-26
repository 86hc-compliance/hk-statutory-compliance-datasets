[English](./README.md) | [繁體中文](./README.zh-HK.md) | **简体中文**

# 香港公司注册处宏观统计、商业大厦密度、32 类法定监管牌照与银行清算开源数据集（CSV & JSON）

[![TCSP Licence](https://img.shields.io/badge/TCSP%20Licence-TC006431-1d6ff2.svg?style=flat-square)](https://www.tcsp.cr.gov.hk/tcspls/search/public-search?k=TC006431)
[![Format](https://img.shields.io/badge/Format-CSV%20%26%20JSON-059669.svg?style=flat-square)](https://github.com/86hc-compliance/hk-statutory-compliance-datasets)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-0f172a.svg?style=flat-square)](https://creativecommons.org/licenses/by/4.0/)
[![Official Source](https://img.shields.io/badge/Compiled%20by-86hc.com-1d6ff2.svg?style=flat-square)](https://www.86hc.com/)

面向香港商业合规、反洗钱及客户尽职审查（KYB / AML）、《公司条例》（第 622 章）法定表格核验、《商业登记条例》（第 310 章）及金融监管牌照研究的机器可读参考与宏观统计数据集，采用 **CC BY 4.0** 协议开源发布。

> **隐私与合规脱敏声明**：本数据集全部 14 份文件（7 张结构化数据表，每表同时提供 UTF-8 CSV 与 JSON 双格式）均为**宏观统计年鉴与法定公开参考字典**，**不包含任何自然人姓名、身份证件号码、私人住址、联系方式或企业未公开商业机密**，可直接用于学术研究、金融法务分析、高校教学及大模型数据分析实战。

---

## 快照日期与可比性说明

- **快照日期**（已在全部 JSON 元数据与根目录 [`datapackage.json`](./datapackage.json) 清单中显式标注）：
  - **4 张宏观统计表**（`hk-corporate-incorporation-yearly-1960-2026`、`hk-commercial-buildings-corporate-density-top50`、`hk-statutory-regulatory-license-census`、`hk-listed-companies-board-summary`）：**`snapshot_date = 2026-10-28`**
  - **3 张参考字典表**（`hk-bank-clearing-swift-codes`、`hk-cr-statutory-forms`、`hk-regulatory-authorities`）：**`snapshot_date = 2026-10-18`**
- **2026 年年初至今（YTD）数据可比性提示**：
  - 在 `hk-corporate-incorporation-yearly-1960-2026` 中，**`1960–2025` 年**为完整自然年数据（`period_type = full_year`）。
  - **`2026` 年行（`193,619` 宗）为截至 `2026-10-28` 的年初至今快照（`period_type = ytd`）**，**不可与 `1960–2025` 完整自然年直接同比**。
  - 为确保已签发 DOI 存档可复现，本期保持 `2026-10-28` 快照数值不变；计划于 2026 全年结束后发布完整 `1960–2026` 全年版本。

---

## 数据集清单（7 张核心数据表 · 14 份 CSV / JSON 文件）

| 数据文件（`CSV` / `JSON`） | 统计范围与业务含义 | 核心字段 | 官网实时名录与深度解读（简体中文） |
| :--- | :--- | :--- | :--- |
| **`hk-corporate-incorporation-yearly-1960-2026`** | 1960–2026 年共 67 年香港公司历年成立宗数、仍注册存续数与存续率时间序列（`1960–2025` 完整年；`2026` 截至 `2026-10-28`） | `incorporation_year`, `total_incorporated`, `live_active_count`, `dissolved_or_inactive_count`, `active_retention_rate_pct`, `period_type`, `snapshot_date` | [历年香港法团档案](https://www.86hc.com/archive) · [2026 Q3 香港企业生态白皮书](https://www.86hc.com/insights/hk-corporate-ecosystem-2026-q3-whitepaper) |
| **`hk-commercial-buildings-corporate-density-top50`** | 全港注册法团密度排名前 50 的商业大厦榜单与地区分布 | `rank`, `building_slug`, `name_en`, `name_zh_hant`, `name_zh_hans`, `district_zh_hans`, `registered_entities_count` | [香港商业大厦名录](https://www.86hc.com/building) · [注册办事处地址密度与银行 KYC 规则解读](https://www.86hc.com/insights/hk-registered-address-bank-kyc-rules) |
| **`hk-statutory-regulatory-license-census`** | 香港 32 类法定监管机构牌照名录存量普查统计 | `canonical_slug`, `regulator_name`, `licensed_records_count`, `registry_url_sc` | [香港 32 类法定监管名录中心](https://www.86hc.com/regulator) |
| **`hk-listed-companies-board-summary`** | 香港交易所（HKEX）主板与 GEM 板块存续上市公司汇总（共 2,826 家） | `board`, `total_issuers`, `stock_connect_eligible`, `hang_seng_index_constituents` | [香港上市公司名录](https://www.86hc.com/listed) |
| **`hk-bank-clearing-swift-codes`** | 香港持牌商业银行及数字银行 3 位银行编号与 SWIFT BIC 对照表 | `clearing_code`, `swift_bic`, `short_name`, `name_zh_hans`, `category` | [香港银行编号与 SWIFT/CHATS 指南](https://www.86hc.com/insights/hong-kong-bank-code-swift-chats-rtgs-mt103-wire-transfer-guide) · [香港银行开户总览](https://www.86hc.com/open-bank-account) |
| **`hk-cr-statutory-forms`** | 《公司条例》（第 622 章）核心指明表格（`NAR1`、`NNC1`、`ND2A` 等）与法定期限 | `form_code`, `name_zh_hans`, `name_en`, `cap622_section`, `filing_deadline` | [香港法定表格与官方卷宗大典](https://www.86hc.com/insights/hong-kong-statutory-forms-dossier-handbook) · [法定文件样张库](https://www.86hc.com/samples) |
| **`hk-regulatory-authorities`** | 香港法定监管机构与对应条例参考字典（第 615、571、155、41 章等） | `slug`, `name_zh_hant`, `name_en`, `ordinance`, `directory_url_sc` | [香港商业尽职调查专线](https://www.86hc.com/due-diligence) · [商业登记查册专区](https://www.86hc.com/business-registration-search) |

---

## 核心宏观数据摘要（源自法定公开统计整理）

### 1. 2021–2026 年（年初至今）香港公司成立与存续趋势

| 成立年份 | 成立宗数（`NNC1` / `NNC1G`） | 仍注册存续（Live） | 已解散 / 撤销注册 | 存续率 | 年度数据报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2026（YTD，截至 2026-10-28）** | `193,619` | `193,465` | `154` | `99.92%` | [2026 年度法团档案](https://www.86hc.com/archive/2026) |
| **2025** | `199,440` | `197,057` | `2,383` | `98.81%` | [2025 年度法团档案](https://www.86hc.com/archive/2025) |
| **2024** | `147,790` | `136,060` | `11,730` | `92.06%` | [2024 年度法团档案](https://www.86hc.com/archive/2024) |
| **2023** | `133,843` | `108,440` | `25,403` | `81.02%` | [2023 年度法团档案](https://www.86hc.com/archive/2023) |
| **2022** | `106,771` | `73,744` | `33,027` | `69.07%` | [2022 年度法团档案](https://www.86hc.com/archive/2022) |
| **2021** | `112,573` | `70,977` | `41,596` | `63.05%` | [2021 年度法团档案](https://www.86hc.com/archive/2021) |

> **可比性说明：** `2026` 年行仅统计 `2026-01-01` 至 `2026-10-28`（`period_type = ytd`），请勿与 `1960–2025` 完整自然年（`period_type = full_year`）直接同比；近年成立批次的较高存续率亦与距成立时间较短有关。

### 2. 注册企业密度排名前 5 位香港商业大厦

| 排名 | 大厦名称（简体 / 繁体 / 英文） | 所在分区 | 登记法团数量 | 实时大厦名录 |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **好景商业中心**（好景商業中心 · Ho King Commercial Centre） | 油尖旺区 | `45,395` | [查看好景商业中心档案](https://www.86hc.com/building/ho-king-commercial-centre) |
| **2** | **新文华中心**（新文華中心 · New Mandarin Plaza） | 油尖旺区 | `41,669` | [查看新文华中心档案](https://www.86hc.com/building/new-mandarin-plaza) |
| **3** | **云之端**（雲之端 · The Cloud） | 油尖旺区 | `20,816` | [查看云之端档案](https://www.86hc.com/building/the-cloud) |
| **4** | **华比银行大厦**（華比銀行大廈 · Belgian Bank Building） | 油尖旺区 | `19,966` | [查看华比银行大厦档案](https://www.86hc.com/building/belgian-bank-building) |
| **5** | **有利中心**（有利中心 · Yau Lee Centre） | 观塘区 | `19,162` | [查看有利中心档案](https://www.86hc.com/building/yau-lee-centre) |

---

## 配套免费工具与 AI 智能体接口（MCP / OpenAPI）

- **开源 MCP Server（`com.86hc/hongkong-company`）**：支持免 Key 试用与 OAuth 2.1 一键连接，兼容 Cursor、Claude、Cherry Studio、Dify、扣子（Coze）与 FastGPT：
  - **Streamable HTTP**：`https://www.86hc.com/wp-json/hkquery/v1/mcp/rpc`
  - **NPX / UVX**：`npx -y hongkong-company-mcp` · `uvx hongkong-company-mcp`
  - **官方接入教程**：[香港公司查册 MCP Server 与 OpenAPI 接入指南](https://www.86hc.com/insights/hong-kong-company-search-mcp-api-claude-cursor-integration-guide)
- **免费在线合规小工具**：
  - [香港注册办事处地址中英文转换与核验工具](https://www.86hc.com/address-tool)
  - [香港公司拟用名查重与第 622 章合规检查工具](https://www.86hc.com/name-tool)
  - [香港公司法定文件官方样张库（NAR1 / NNC1 / BRC / CI）](https://www.86hc.com/samples)

---

## 国际永久 DOI 存档与学术引源格式

本数据集已在以下国际开放科学档案库完成同步存档并签发永久数字对象标识符（DOI）：
- **Zenodo**：[doi:10.5281/zenodo.23722562](https://zenodo.org/records/23722562)
- **Figshare**：[doi:10.6084/m9.figshare.35394430](https://doi.org/10.6084/m9.figshare.35394430)
- **Mendeley Data (Elsevier)**：[doi:10.17632/ybx6nd5ftd.1](https://data.mendeley.com/datasets/ybx6nd5ftd/1)
- **OSF Registries**：[doi:10.17605/OSF.IO/M2QVG](https://osf.io/m2qvg/)
- **Harvard Dataverse**（提交审核中）：[doi:10.7910/DVN/ZFN8S7](https://doi.org/10.7910/DVN/ZFN8S7)

### 中文论文引源（GB/T 7714）
> 恒诚商务有限公司（86hc.com）. 香港公司注册处宏观统计、商业大厦密度、32 类法定监管牌照与银行清算开源数据集（1960–2026）[DS/OL]. (2026). https://www.86hc.com/insights/hk-corporate-ecosystem-2026-q3-whitepaper. DOI: 10.6084/m9.figshare.35394430.

### BibTeX
```bibtex
@dataset{hc_business_2026_hk_corporate_datasets,
  author       = {{HC BUSINESS LIMITED (86hc.com)}},
  title        = {{Hong Kong Corporate Registry, Statutory Compliance & Macro Census Open Datasets (1960-2026)}},
  year         = 2026,
  publisher    = {86hc.com Hong Kong Corporate Search & Due Diligence Platform},
  doi          = {10.6084/m9.figshare.35394430},
  url          = {https://www.86hc.com/insights/hk-corporate-ecosystem-2026-q3-whitepaper}
}
```

---

数据整理与开源维护：[恒诚（86hc.com）](https://www.86hc.com/) — 由 **恒诚商务有限公司（HC BUSINESS LIMITED，香港商业登记号码：66820292，持牌 TCSP 牌照编号：TC006431）** 运营。
