# expense-reimbursement-skill

A [Claude Cowork](https://claude.ai) skill for end-to-end processing of Chinese business travel expense reimbursements (中文商务差旅报销全流程).

## What it does

This skill automates the four-step workflow for preparing a Chinese business expense report:

| Step | Name | What it produces |
|------|------|-----------------|
| **Step 1** | Invoice Scan (发票汇总) | Reads all PDF/PNG invoice files, extracts key fields, and builds a `发票汇总` sheet |
| **Step 2** | Expense Log (报销总表) | Processes WeChat Pay / Alipay / Meituan / GAGA records and classifies each transaction |
| **Step 3** | Invoice Matching (发票匹配) | Matches invoices to expense rows, annotates match status, and populates the Teammate's Area |
| **Step 4** | File Renaming (文件重命名) | Renames all invoice PDFs/PNGs and supplementary docs to a consistent, human-readable format |

Steps can be run independently or in sequence, and are designed to be iterated with the user until confirmed complete.

## Output

A single Excel workbook (`报销总表.xlsx`) with three sheets:

- **报销总表** — All reimbursable expense rows (my expenses + Teammate's Area), columns A–K
- **待确认** — Non-reimbursable or ambiguous records
- **发票汇总** — Invoice registry with match-status annotations, plus supplementary docs section

Renamed files follow the pattern:
```
Meal_0305_肯德基_165.pdf
Hotel_0306_某酒店_5830.pdf
Transport_0308_滴滴_116.6.pdf
Transport_0301_滴滴_行程单.pdf    ← supplementary doc
Hotel_0301_某酒店_水单.pdf        ← hotel folio
```

## Supported input formats

| Source | Format |
|--------|--------|
| Chinese e-invoices (增值税电子发票) | `.pdf` |
| POS / platform invoice screenshots | `.png` / `.jpg` |
| Hotel folio / water bill (水单) | `.pdf` |
| Didi trip report (行程单) | `.pdf` |
| WeChat Pay bill (微信账单) | `.xlsx` |
| Alipay records (支付宝) | Screenshot |
| Meituan orders (美团) | Screenshot |
| GAGA store card (储值卡) | Screenshot |

## Key features

- **Smart invoice extraction** — handles the `（小写）` amount marker and correctly targets the seller (销售方), not the buyer
- **PNG/image invoice support** — uses Claude vision to extract fields from image-format invoices
- **Supplementary doc handling** — water bills and trip reports are tracked separately and linked to their corresponding invoices in the K column
- **Merchant alias resolution** — handles cases where the invoice company name differs from the payment merchant name (e.g., 上海茵赫实业有限公司 = Manner Coffee)
- **Multi-row invoice matching** — supports one invoice covering multiple expense rows (e.g., a combined meal)
- **Duplicate detection** — flags duplicate invoice downloads for manual cleanup
- **Collision-safe renaming** — same-day same-merchant invoices automatically get `(1)`, `(2)` suffixes

## Installation

1. Download `expense-reimbursement.skill`
2. In Claude Cowork, go to **Plugins & Skills → Install from file**
3. Select the downloaded `.skill` file

Or drag the `.skill` file directly into the Cowork window.

## Trigger phrases

This skill activates when you mention:

`报销` · `发票` · `消费记录` · `reimbursement` · `invoice` · `WeChat bill` · `微信账单` · `支付宝` · `美团截图`

## Requirements

- [Claude Cowork](https://claude.ai) (desktop app)
- Python packages installed automatically: `pdfplumber`, `openpyxl`, `pandas`, `numbers-parser`

