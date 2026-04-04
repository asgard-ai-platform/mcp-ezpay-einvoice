# mcp-ezpay-einvoice

**ezPay 電子發票 MCP 伺服器**

[![PyPI version](https://img.shields.io/pypi/v/mcp-ezpay-einvoice)](https://pypi.org/project/mcp-ezpay-einvoice/)
[![Python](https://img.shields.io/pypi/pyversions/mcp-ezpay-einvoice)](https://pypi.org/project/mcp-ezpay-einvoice/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![MCP](https://img.shields.io/badge/MCP-compatible-blue)](https://modelcontextprotocol.io/)
[![GitHub stars](https://img.shields.io/github/stars/asgard-ai-platform/mcp-ezpay-einvoice)](https://github.com/asgard-ai-platform/mcp-ezpay-einvoice/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/asgard-ai-platform/mcp-ezpay-einvoice)](https://github.com/asgard-ai-platform/mcp-ezpay-einvoice/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/asgard-ai-platform/mcp-ezpay-einvoice)](https://github.com/asgard-ai-platform/mcp-ezpay-einvoice/commits/main)

[English](README.md)

---

## 概述

透過 [ezPay](https://www.ezpay.com.tw/) 平台，提供完整台灣電子發票生命週期的 MCP (Model Context Protocol) 伺服器。內建 7 個 AI 可呼叫工具，涵蓋發票開立（B2B/B2C）、觸發開立、作廢、折讓（退款）、以及查詢功能，可透過標準 MCP 協定供 Claude 等 AI 助理使用。

[Asgard AI Platform](https://github.com/asgard-ai-platform) 開源生態系的一部分。

## 功能

- **issue_invoice** -- 開立 B2B（營業人）或 B2C（個人）電子發票，支援多品項、稅別、載具及捐贈碼
- **trigger_invoice** -- 觸發延遲開立或預約開立的發票
- **void_invoice** -- 於允許期間內作廢已開立的發票
- **issue_allowance** -- 針對既有發票開立折讓（部分退款）
- **trigger_allowance** -- 確認或取消待處理的折讓
- **void_allowance** -- 作廢已確認的折讓
- **query_invoice** -- 依發票號碼或訂單編號查詢發票明細
- **AES-256-CBC 加密** -- 實作 ezPay 加密表單 POST 協定（URL 編碼、PKCS7 填充、AES 加密、十六進位編碼）
- **CheckCode 驗證** -- SHA-256 回應驗證機制
- **雙環境支援** -- 支援測試環境（`cinv.ezpay.com.tw`）及正式環境（`inv.ezpay.com.tw`）

## 先決條件

- Python 3.10 以上
- [uv](https://github.com/astral-sh/uv)（建議）或 pip
- ezPay 商店帳號與 API 憑證（MerchantID、HashKey、HashIV）
  - 測試環境：至 https://cinv.ezpay.com.tw/ 註冊
  - 正式環境：至 https://inv.ezpay.com.tw/ 註冊

## 安裝

```bash
# 複製專案
git clone https://github.com/asgard-ai-platform/mcp-ezpay-einvoice.git
cd mcp-ezpay-einvoice

# 建立虛擬環境並安裝相依套件
uv venv && source .venv/bin/activate
uv pip install -e .

# 設定憑證
cp .env.example .env
# 編輯 .env 填入你的 ezPay 商店憑證

# 測試連線
python scripts/auth/test_connection.py
```

## 環境變數設定

| 環境變數 | 必填 | 說明 |
|---------|------|------|
| `EZPAY_MERCHANT_ID` | 是 | ezPay 商店代號 |
| `EZPAY_HASH_KEY` | 是 | AES-256 加密金鑰（32 字元） |
| `EZPAY_HASH_IV` | 是 | AES-CBC 初始向量（16 字元） |
| `EZPAY_IS_PRODUCTION` | 否 | 設為 `true` 使用正式環境，預設為 `false`（測試環境） |

## 使用方式

### Claude Desktop / Claude Code 整合

本伺服器透過專案內的 `.mcp.json` 設定檔與 Claude 整合：

```json
{
  "mcpServers": {
    "ezpay-einvoice": {
      "command": "python",
      "args": ["mcp_server.py"],
      "cwd": "/path/to/mcp-ezpay-einvoice",
      "env": {
        "PYTHONPATH": "/path/to/mcp-ezpay-einvoice",
        "EZPAY_MERCHANT_ID": "your_merchant_id",
        "EZPAY_HASH_KEY": "your_hash_key",
        "EZPAY_HASH_IV": "your_hash_iv",
        "EZPAY_IS_PRODUCTION": "false"
      }
    }
  }
}
```

Claude Desktop 使用者請將此設定加入 `claude_desktop_config.json`。Claude Code 會自動偵測專案根目錄的 `.mcp.json`。

### 命令列測試

```bash
# 驗證憑證與連線
python scripts/auth/test_connection.py

# 執行全部 7 個工具的端對端測試
python tests/test_all_tools.py

# 啟動 MCP 伺服器
python mcp_server.py
```

## 實際應用情境

### 電商：結帳後自動開立 B2C 發票

消費者完成付款後，AI 助理可自動開立 B2C 發票，支援手機條碼載具、自然人憑證載具或 ezPay 載具，亦可透過愛心碼捐贈發票。

### B2B 開票：含買方統一編號的發票

針對企業客戶，開立含買方統編、公司名稱及地址的 B2B 發票。B2B 發票必須列印紙本。

### 訂閱制：預約開立發票

使用延遲開立（`status='0'`）或預約開立（`status='3'`）模式預先建立發票，於扣款時再觸發開立。適用於定期訂閱服務。

### 退款處理：開立折讓進行部分退款

當消費者退貨或要求部分退款時，針對原始發票開立折讓。支援待確認模式，適用於需審核的工作流程。

### 發票管理：查詢與作廢

依發票號碼或訂單編號查詢發票明細，需要時可作廢發票或折讓並記錄原因。

## 工具一覽

| 工具 | 說明 | 主要參數 |
|------|------|----------|
| `issue_invoice` | 開立 B2B/B2C 電子發票 | `category`, `buyer_name`, `tax_type`, `amt`, `total_amt`, `item_name`, `item_count`, `item_price`, `print_flag` |
| `trigger_invoice` | 觸發延遲/預約發票 | `invoice_trans_no`, `merchant_order_no`, `total_amt` |
| `void_invoice` | 作廢已開立發票 | `invoice_number`, `invalid_reason` |
| `issue_allowance` | 開立折讓 | `invoice_no`, `item_name`, `item_count`, `item_price`, `total_amt` |
| `trigger_allowance` | 確認或取消待處理折讓 | `allowance_no`, `allowance_status`（`C`=確認, `D`=取消） |
| `void_allowance` | 作廢已確認折讓 | `allowance_no`, `invalid_reason` |
| `query_invoice` | 查詢發票明細 | `search_type`（`0`=依發票號碼, `1`=依訂單編號） |

## 錯誤代碼參考

常見 ezPay API 回應狀態碼：

| 狀態碼 | 說明 |
|--------|------|
| `SUCCESS` | 操作成功 |
| `LIB10001` | 商店代號不存在 |
| `LIB10002` | 加密驗證失敗 |
| `LIB10003` | 時間戳記已過期 |
| `INV10001` | 商店自訂編號重複 |
| `INV10003` | 發票號碼不存在 |
| `INV20001` | 發票已作廢 |
| `INV20002` | 發票作廢期限已過 |
| `ALW10001` | 折讓金額超過發票金額 |
| `ALW10002` | 折讓號碼不存在 |

完整錯誤代碼請參閱 [ezPay API 文件](https://inv.ezpay.com.tw/)。

## 架構

```
stdio (JSON-RPC 2.0)
  -> mcp_server.py           入口，透過 side-effect import 觸發工具註冊
    -> app.py                FastMCP("mcp-ezpay-einvoice") 單例
      -> tools/invoice_tools.py    7 個 @mcp.tool() 裝飾器函式
        -> connectors/ezpay_client.py   加密表單 POST 連接器
          -> auth/ezpay_crypto.py       AES-256-CBC 加密 + CheckCode 驗證
            -> config/settings.py       端點、URL 建構、環境變數設定
```

```
mcp-ezpay-einvoice/
|-- app.py                          # FastMCP 伺服器單例
|-- mcp_server.py                   # 入口（stdio 傳輸）
|-- config/settings.py              # API 端點、URL 建構、憑證
|-- connectors/ezpay_client.py      # 加密表單 POST 連接器
|-- auth/ezpay_crypto.py            # AES-256-CBC 加密、CheckCode
|-- tools/invoice_tools.py          # 7 個 MCP 工具（發票 + 折讓生命週期）
|-- tests/test_all_tools.py         # 端對端測試
|-- scripts/auth/test_connection.py # 連線與憑證驗證
|-- .mcp.json                       # Claude Code 自動偵測設定
`-- .env.example                    # 環境變數範本
```

## 貢獻

詳見 [CONTRIBUTING.md](CONTRIBUTING.md) 的設定說明與開發指南。

1. Fork 此專案
2. 建立功能分支：`git checkout -b feat/your-feature`
3. 修改並執行測試
4. 提交 Pull Request

## 授權

MIT License -- 詳見 [LICENSE](LICENSE)。

## Asgard 生態系

本伺服器為 Asgard AI Platform 的一部分，將 AI 助理連接至電商、金融、政府開放資料等真實世界服務。查看完整 [Asgard AI Platform](https://github.com/asgard-ai-platform)。
