[English](./README.md) | **繁體中文** | [简体中文](./README.zh-CN.md)

# 香港公司註冊處宏觀統計、商業大廈密度、32 類法定監管牌照與銀行清算開源數據集（CSV & JSON）

[![TCSP Licence](https://img.shields.io/badge/TCSP%20Licence-TC006431-1d6ff2.svg?style=flat-square)](https://www.tcsp.cr.gov.hk/tcspls/search/public-search?k=TC006431)
[![Format](https://img.shields.io/badge/Format-CSV%20%26%20JSON-059669.svg?style=flat-square)](https://github.com/86hc-compliance/hk-statutory-compliance-datasets)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-0f172a.svg?style=flat-square)](https://creativecommons.org/licenses/by/4.0/)
[![Official Source](https://img.shields.io/badge/Compiled%20by-86hc.com-1d6ff2.svg?style=flat-square)](https://www.86hc.com/tc/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23722562.svg)](https://doi.org/10.5281/zenodo.23722562)

面向香港商業合規、打擊洗錢及客戶盡職審查（KYB / AML）、《公司條例》（第 622 章）法定表格核驗、《商業登記條例》（第 310 章）及金融監管牌照研究的機器可讀參考與宏觀統計數據集，採用 **CC BY 4.0** 協議開源發布。

> **私隱與合規脫敏聲明**：本數據集全部 14 份檔案（7 張結構化數據表，每表同時提供 UTF-8 CSV 與 JSON 雙格式）均為**宏觀統計年鑑及法定公開參考字典**，**不包含任何自然人姓名、身份證號碼、私人住址、聯絡方式或企業未公開商業機密**，可直接用於學術研究、金融法務分析、高校教學及數據分析實戰。

---

## 快照日期與可比性說明

- **快照日期**（已於全部 JSON 元數據及根目錄 [`datapackage.json`](./datapackage.json) 清單明確標註）：
  - **4 張宏觀統計表**（`hk-corporate-incorporation-yearly-1960-2026`、`hk-commercial-buildings-corporate-density-top50`、`hk-statutory-regulatory-license-census`、`hk-listed-companies-board-summary`）：**`snapshot_date = 2026-10-28`**
  - **3 張參考字典表**（`hk-bank-clearing-swift-codes`、`hk-cr-statutory-forms`、`hk-regulatory-authorities`）：**`snapshot_date = 2026-10-18`**
- **2026 年年初至今（YTD）數據可比性提示**：
  - 於 `hk-corporate-incorporation-yearly-1960-2026` 內，**`1960–2025` 年**為完整曆年數據（`period_type = full_year`）。
  - **`2026` 年行（`193,619` 宗）為截至 `2026-10-28` 的年初至今快照（`period_type = ytd`）**，**不可直接與 `1960–2025` 完整曆年比較**。
  - 為確保已簽發 DOI 存檔可重現，本期保持 `2026-10-28` 快照數值不變；計劃於 2026 年全年完結後發布完整 `1960–2026` 全年版本。

---

## 數據集清單（7 張核心數據表 · 14 份 CSV / JSON 檔案）

數據檔案位於本倉庫 [`datasets/`](./datasets/) 目錄：

| 數據檔案（`CSV` / `JSON`） | 統計範圍與內容 | 核心欄位 | 官網實時名冊與深度解讀（香港繁體） |
| :--- | :--- | :--- | :--- |
| **`hk-corporate-incorporation-yearly-1960-2026`** | 1960–2026 年共 67 年香港公司歷年成立宗數、仍註冊存續數與存續率時間序列（`1960–2025` 完整年；`2026` 截至 `2026-10-28`） | `incorporation_year`, `total_incorporated`, `live_active_count`, `dissolved_or_inactive_count`, `active_retention_rate_pct`, `period_type`, `snapshot_date` | [歷年法團檔案](https://www.86hc.com/tc/archive) · [2026 Q3 香港企業生態白皮書](https://www.86hc.com/tc/insights/hk-corporate-ecosystem-2026-q3-whitepaper) |
| **`hk-commercial-buildings-corporate-density-top50`** | 全港註冊法團密度排名前 50 的商業大廈榜單與地區分佈 | `rank`, `building_slug`, `name_en`, `name_zh_hant`, `district_en`, `registered_entities_count` | [香港商業大廈名冊](https://www.86hc.com/tc/building) |
| **`hk-statutory-regulatory-license-census`** | 香港 32 類法定監管機構牌照名冊存量普查統計 | `canonical_slug`, `regulator_name`, `licensed_records_count`, `registry_url_tc` | [香港 32 間法定監管名冊](https://www.86hc.com/tc/regulator) |
| **`hk-listed-companies-board-summary`** | 香港交易所（HKEX）主板與 GEM 存續上市公司匯總（共 2,826 間） | `board`, `total_issuers`, `stock_connect_eligible`, `hang_seng_index_constituents` | [香港上市公司名冊](https://www.86hc.com/tc/listed) |
| **`hk-bank-clearing-swift-codes`** | 香港持牌商業銀行及數字銀行 3 位銀行代碼與 SWIFT BIC 對照表 | `clearing_code`, `swift_bic`, `short_name`, `name_zh_hant`, `category` | [香港銀行代碼與 SWIFT/CHATS 指南](https://www.86hc.com/tc/insights/hong-kong-bank-code-swift-chats-rtgs-mt103-wire-transfer-guide) · [香港銀行開戶總覽](https://www.86hc.com/tc/open-bank-account) |
| **`hk-cr-statutory-forms`** | 《公司條例》（第 622 章）核心指明表格（`NAR1`、`NNC1`、`ND2A`、`NSC1`、`NR1`、`NDR1` 等）與法定期限 | `form_code`, `name_zh_hant`, `name_en`, `cap622_section`, `filing_deadline` | [香港法定表格與官方存檔指南](https://www.86hc.com/tc/insights/hong-kong-statutory-forms-dossier-handbook) · [法定文件樣張庫](https://www.86hc.com/tc/samples) |
| **`hk-regulatory-authorities`** | 香港法定監管機構與對應條例參考字典（第 615、571、155、41 章等） | `slug`, `name_zh_hant`, `name_en`, `ordinance`, `directory_url_tc` | [商業盡職審查專頁](https://www.86hc.com/tc/due-diligence) · [商業登記查冊](https://www.86hc.com/tc/business-registration-search) · [涉訴查冊](https://www.86hc.com/tc/litigation-search) |

---

## 核心宏觀數據摘要（源自法定公開統計整理）

### 1. 2021–2026 年（年初至今）香港公司成立與存續趨勢

| 成立年份 | 成立宗數（`NNC1` / `NNC1G`） | 仍註冊存續（Live） | 已解散 / 撤銷註冊 | 存續率 | 年度數據報告 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **2026（YTD，截至 2026-10-28）** | `193,619` | `193,465` | `154` | `99.92%` | [2026 年度法團檔案](https://www.86hc.com/tc/archive/2026) |
| **2025** | `199,440` | `197,057` | `2,383` | `98.81%` | [2025 年度法團檔案](https://www.86hc.com/tc/archive/2025) |
| **2024** | `147,790` | `136,060` | `11,730` | `92.06%` | [2024 年度法團檔案](https://www.86hc.com/tc/archive/2024) |
| **2023** | `133,843` | `108,440` | `25,403` | `81.02%` | [2023 年度法團檔案](https://www.86hc.com/tc/archive/2023) |
| **2022** | `106,771` | `73,744` | `33,027` | `69.07%` | [2022 年度法團檔案](https://www.86hc.com/tc/archive/2022) |
| **2021** | `112,573` | `70,977` | `41,596` | `63.05%` | [2021 年度法團檔案](https://www.86hc.com/tc/archive/2021) |

> **可比性說明**：`2026` 年行僅統計 `2026-01-01` 至 `2026-10-28`（`period_type = ytd`），請勿與 `1960–2025` 完整曆年（`period_type = full_year`）直接比較；近年成立批次的較高存續率亦與距成立時間較短有關。

### 2. 註冊企業密度排名前 5 位香港商業大廈

| 排名 | 大廈名稱（香港官方繁體 / 英文） | 所在分區 | 登記法團數量 | 實時大廈名冊 |
| :---: | :--- | :--- | :---: | :--- |
| **1** | **好景商業中心**（Ho King Commercial Centre） | 油尖旺區 | `45,395` | [查閱好景商業中心名冊](https://www.86hc.com/tc/building/ho-king-commercial-centre) |
| **2** | **新文華中心**（New Mandarin Plaza） | 油尖旺區 | `41,669` | [查閱新文華中心名冊](https://www.86hc.com/tc/building/new-mandarin-plaza) |
| **3** | **雲之端**（The Cloud） | 油尖旺區 | `20,816` | [查閱雲之端名冊](https://www.86hc.com/tc/building/the-cloud) |
| **4** | **華比銀行大廈**（Belgian Bank Building） | 油尖旺區 | `19,966` | [查閱華比銀行大廈名冊](https://www.86hc.com/tc/building/belgian-bank-building) |
| **5** | **有利中心**（Yau Lee Centre） | 觀塘區 | `19,162` | [查閱有利中心名冊](https://www.86hc.com/tc/building/yau-lee-centre) |

---

## 香港銀行代碼 / SWIFT 與公司註冊處法定表格速查

以下兩張參考表直接整理自本倉庫 [`datasets/`](./datasets/) 下的 `CC BY 4.0` 檔案（`snapshot_date = 2026-10-18`）。

### 香港主要持牌銀行 3 位清算代碼與 SWIFT BIC 對照表（`hk-bank-clearing-swift-codes`）

| 3 位銀行代碼 | SWIFT BIC | 香港官方繁體全稱 | 銀行類別 |
| :---: | :--- | :--- | :--- |
| `004` | `HSBCHKHHHKH` | 香港上海滙豐銀行有限公司 | 持牌銀行（發鈔銀行） |
| `012` | `BKCHHKHHXXX` | 中國銀行(香港)有限公司 | 持牌銀行（發鈔銀行及人民幣清算行） |
| `003` | `SCBLHKHHXXX` | 渣打銀行(香港)有限公司 | 持牌銀行（發鈔銀行） |
| `024` | `HASEHKHHXXX` | 恒生銀行有限公司 | 持牌銀行 |
| `035` | `OCBCHKHHXXX` | 華僑銀行(香港)有限公司 | 持牌銀行 |
| `016` | `DHBKHKHHXXX` | 星展銀行(香港)有限公司 | 持牌銀行 |
| `006` | `CITIHKHXXXX` | 花旗銀行(香港)有限公司 | 持牌銀行 |
| `015` | `BEASHKHHXXX` | 東亞銀行有限公司 | 持牌銀行 |
| `020` | `WUBAHKHHXXX` | 招商永隆銀行有限公司 | 持牌銀行 |
| `009` | `CCBQHKAX` | 中國建設銀行(亞洲)股份有限公司 | 持牌銀行 |
| `387` | `ZABKHKHHXXX` | 眾安銀行有限公司 | 持牌數字銀行 |
| `389` | `MOXBHKHHXXX` | Mox Bank Limited | 持牌數字銀行 |

### 香港公司註冊處《公司條例》（第 622 章）常用指明表格索引（`hk-cr-statutory-forms`）

| 表格代碼 | 法定中文名稱（香港官方繁體） | 對應條文 | 法定交付期限 |
| :---: | :--- | :--- | :--- |
| `NAR1` | 周年申報表 | 第 662 條 | 成立周年日後 42 日內 |
| `NNC1` | 法團成立表格（股份有限公司） | 第 67(1)(b) 條 | 申請公司成立登記時 |
| `NNC1G` | 法團成立表格（股份有限公司以外的公司） | 第 67(1)(b) 條 | 申請公司成立登記時 |
| `ND2A` | 更改公司秘書及董事通知書（委任／停任） | 第 645、652 條 | 委任或停任後 15 日內 |
| `ND2B` | 更改公司秘書及董事詳情通知書 | 第 645、652 條 | 詳情更改後 15 日內 |
| `NSC1` | 股份配發申報書 | 第 142 條 | 股份配發後 1 個月內 |
| `NR1` | 註冊辦事處地址更改通知書 | 第 658(3) 條 | 地址更改後 15 日內 |
| `NNC2` | 更改公司名稱通知書 | 第 107(2) 條 | 特別決議通過後 15 日內 |
| `NDR1` | 撤銷註冊申請書（私人公司或擔保有限公司） | 第 750 條 | 稅務局不反對通知書（`IR1263`）發出後 3 個月內 |

---

## 配套免費工具與 AI 智能體接口（MCP / OpenAPI）

- **開源 MCP Server（`com.86hc/hongkong-company`）**：支援免 Key 試用與 OAuth 2.1 一鍵連結，兼容 Claude、Cursor、VS Code 及 Dify：
  - **Streamable HTTP**：`https://www.86hc.com/wp-json/hkquery/v1/mcp/rpc`
  - **NPX / UVX**：`npx -y hongkong-company-mcp` · `uvx hongkong-company-mcp`
  - **官方接入指南**：[香港公司查冊 MCP Server 與 OpenAPI 接入指南](https://www.86hc.com/tc/insights/hong-kong-company-search-mcp-api-claude-cursor-integration-guide)
- **免費網上合規工具**：
  - [香港註冊辦事處地址中英文轉換及核驗工具](https://www.86hc.com/tc/address-tool)
  - [香港公司擬用名稱查重及第 622 章合規檢查工具](https://www.86hc.com/tc/name-tool)
  - [香港公司法定文件官方樣張庫（NAR1 / NNC1 / BRC / CI）](https://www.86hc.com/tc/samples)

---

## 國際永久 DOI 存檔與學術引源格式

本數據集已於以下國際開放科學檔案庫同步存檔並簽發永久數字對象識別符（DOI）：
- **Zenodo**：[doi:10.5281/zenodo.23722562](https://zenodo.org/records/23722562)
- **Figshare**：[doi:10.6084/m9.figshare.35394430](https://doi.org/10.6084/m9.figshare.35394430)
- **Mendeley Data (Elsevier)**：[doi:10.17632/ybx6nd5ftd.1](https://data.mendeley.com/datasets/ybx6nd5ftd/1)
- **OSF Registries**：[doi:10.17605/OSF.IO/M2QVG](https://osf.io/m2qvg/)
- **Harvard Dataverse**（審核中）：[doi:10.7910/DVN/ZFN8S7](https://doi.org/10.7910/DVN/ZFN8S7)

### BibTeX
```bibtex
@dataset{hc_business_2026_hk_corporate_datasets,
  author       = {{HC BUSINESS LIMITED (86hc.com)}},
  title        = {{Hong Kong Corporate Registry, Statutory Compliance & Macro Census Open Datasets (1960-2026)}},
  year         = 2026,
  publisher    = {86hc.com Hong Kong Corporate Search & Due Diligence Platform},
  doi          = {10.5281/zenodo.23722562},
  url          = {https://www.86hc.com/tc/insights/hk-corporate-ecosystem-2026-q3-whitepaper}
}
```

---

數據整理與開源維護：[恒誠（86hc.com）](https://www.86hc.com/tc/) — 由 **恒誠商務有限公司（HC BUSINESS LIMITED，香港商業登記號碼：66820292，持牌 TCSP 牌照編號：TC006431）** 營運。
