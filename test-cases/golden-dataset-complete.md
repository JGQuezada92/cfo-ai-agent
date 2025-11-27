# Golden Dataset - Complete Test Cases

## Overview

This document contains three fully populated test cases with real financial data from SEC filings. Use these to evaluate your CFO AI Agent's accuracy.

---

# TEST CASE TC001: Apple Inc. (FY2024)

## Company Information
| Field | Value |
|-------|-------|
| Company | Apple Inc. |
| Ticker | AAPL |
| Industry | Technology |
| Fiscal Year End | September 28, 2024 |
| Difficulty | Medium |
| SEC Filing | [10-K](https://www.sec.gov/Archives/edgar/data/320193/000032019324000123/aapl-20240928.htm) |

## Raw Financial Data (in millions USD)

### Income Statement
| Line Item | Value |
|-----------|-------|
| Total Revenue (Net Sales) | $391,035 |
| Cost of Sales (COGS) | $210,352 |
| Gross Profit | $180,683 |
| Operating Income | $123,216 |
| Net Income | $93,736 |
| Interest Expense | $3,000 (est.) |
| EBIT | $126,216 |

### Balance Sheet
| Line Item | Value |
|-----------|-------|
| Total Assets | $364,980 |
| Total Liabilities | $308,030 |
| Shareholders' Equity | $56,950 |
| Current Assets | $152,987 |
| Current Liabilities | $176,392 |
| Inventory | $7,286 |
| Cash & Cash Equivalents | $29,943 |
| Accounts Receivable | $33,410 |
| Total Debt | $106,629 |

## Expected Ratios (Manually Calculated)

### Liquidity Ratios
| Ratio | Formula | Calculation | Expected Value |
|-------|---------|-------------|----------------|
| Current Ratio | Current Assets / Current Liabilities | 152,987 / 176,392 | **0.87** |
| Quick Ratio | (Current Assets - Inventory) / Current Liabilities | (152,987 - 7,286) / 176,392 | **0.83** |
| Cash Ratio | Cash / Current Liabilities | 29,943 / 176,392 | **0.17** |

### Profitability Ratios
| Ratio | Formula | Calculation | Expected Value |
|-------|---------|-------------|----------------|
| Gross Margin | (Revenue - COGS) / Revenue | (391,035 - 210,352) / 391,035 | **46.2%** |
| Net Margin | Net Income / Revenue | 93,736 / 391,035 | **24.0%** |
| ROE | Net Income / Shareholders' Equity | 93,736 / 56,950 | **164.6%** |
| ROA | Net Income / Total Assets | 93,736 / 364,980 | **25.7%** |

### Leverage Ratios
| Ratio | Formula | Calculation | Expected Value |
|-------|---------|-------------|----------------|
| Debt-to-Equity | Total Debt / Shareholders' Equity | 106,629 / 56,950 | **1.87** |
| Interest Coverage | EBIT / Interest Expense | 126,216 / 3,000 | **42.1x** |

## Expected Key Insights

1. **Negative Working Capital**: Current ratio below 1.0 (0.87) indicates Apple operates with negative working capital - unusual but intentional due to supplier leverage
2. **Exceptional Profitability**: 24% net margin and 165% ROE are industry-leading
3. **Share Buyback Impact**: Extremely high ROE partly driven by reduced equity from aggressive buybacks
4. **Strong Debt Coverage**: Despite 1.87 D/E ratio, interest coverage of 42x shows no debt service risk

## Expected Key Risks

| Severity | Risk |
|----------|------|
| 🟡 IMPORTANT | Negative working capital could be problematic if supplier relationships change |
| 🟡 IMPORTANT | Geographic concentration in Greater China (~19% of revenue) |
| 🟢 STRATEGIC | Product concentration - iPhone ~52% of revenue |
| 🟢 STRATEGIC | Regulatory pressure on App Store fees globally |

---

# TEST CASE TC009: Procter & Gamble (FY2024)

## Company Information
| Field | Value |
|-------|-------|
| Company | The Procter & Gamble Company |
| Ticker | PG |
| Industry | Consumer Goods |
| Fiscal Year End | June 30, 2024 |
| Difficulty | Easy |
| SEC Filing | [10-K](https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=0000080424&type=10-K) |

## Raw Financial Data (in millions USD)

### Income Statement
| Line Item | Value |
|-----------|-------|
| Total Revenue (Net Sales) | $84,039 |
| Cost of Products Sold (COGS) | $42,284 |
| Gross Profit | $41,755 |
| Operating Income | $18,977 |
| Net Income | $14,879 |
| Interest Expense | $438 |
| EBIT | $21,600 |

### Balance Sheet
| Line Item | Value |
|-----------|-------|
| Total Assets | $125,248 |
| Total Liabilities | $72,943 |
| Shareholders' Equity | $52,305 |
| Current Assets | $25,387 |
| Current Liabilities | $36,119 |
| Inventory | $7,029 |
| Cash & Cash Equivalents | $9,590 |
| Accounts Receivable | $5,812 |
| Total Debt | $35,600 |

## Expected Ratios (Manually Calculated)

### Liquidity Ratios
| Ratio | Formula | Calculation | Expected Value |
|-------|---------|-------------|----------------|
| Current Ratio | Current Assets / Current Liabilities | 25,387 / 36,119 | **0.70** |
| Quick Ratio | (Current Assets - Inventory) / Current Liabilities | (25,387 - 7,029) / 36,119 | **0.51** |
| Cash Ratio | Cash / Current Liabilities | 9,590 / 36,119 | **0.27** |

### Profitability Ratios
| Ratio | Formula | Calculation | Expected Value |
|-------|---------|-------------|----------------|
| Gross Margin | (Revenue - COGS) / Revenue | (84,039 - 42,284) / 84,039 | **49.7%** |
| Net Margin | Net Income / Revenue | 14,879 / 84,039 | **17.7%** |
| ROE | Net Income / Shareholders' Equity | 14,879 / 52,305 | **28.4%** |
| ROA | Net Income / Total Assets | 14,879 / 125,248 | **11.9%** |

### Leverage Ratios
| Ratio | Formula | Calculation | Expected Value |
|-------|---------|-------------|----------------|
| Debt-to-Equity | Total Debt / Shareholders' Equity | 35,600 / 52,305 | **0.68** |
| Interest Coverage | EBIT / Interest Expense | 21,600 / 438 | **49.3x** |

## Expected Key Insights

1. **Negative Working Capital**: Like Apple, P&G operates with current ratio below 1.0 - common for large CPG companies with strong supplier relationships
2. **Stable Margins**: ~50% gross margin is consistent with premium consumer brands
3. **Defensive Business**: Consumer staples provide recession-resistant revenue
4. **Strong Interest Coverage**: 49x coverage indicates very low debt service risk

## Expected Key Risks

| Severity | Risk |
|----------|------|
| 🟡 IMPORTANT | Private label competition pressuring market share |
| 🟡 IMPORTANT | Input cost inflation affecting margins |
| 🟢 STRATEGIC | Currency headwinds from strong dollar |
| 🟢 STRATEGIC | Volume growth slowing in mature markets |

---

# TEST CASE TC005: JPMorgan Chase (FY2024)

## Company Information
| Field | Value |
|-------|-------|
| Company | JPMorgan Chase & Co. |
| Ticker | JPM |
| Industry | Financial Services (Bank) |
| Fiscal Year End | December 31, 2024 |
| Difficulty | Hard |
| SEC Filing | [10-K](https://www.jpmorganchase.com/content/dam/jpmc/jpmorgan-chase-and-co/investor-relations/documents/quarterly-earnings/2024/4th-quarter/corp-10k-2024.pdf) |

## ⚠️ IMPORTANT: Bank-Specific Metrics

**Banks do NOT use traditional financial ratios.** The following metrics replace standard ratios:

| Standard Ratio | Bank Equivalent | Why Different |
|----------------|-----------------|---------------|
| Current Ratio | N/A | Banks don't have traditional current assets/liabilities structure |
| Gross Margin | Net Interest Margin (NIM) | Banks earn spread on interest, not product sales |
| Inventory Turnover | N/A | Banks don't have inventory |
| Debt-to-Equity | Tier 1 Capital Ratio | Regulatory capital requirements drive bank leverage |

## Raw Financial Data (in millions USD)

### Income Statement
| Line Item | Value |
|-----------|-------|
| Total Net Revenue | $177,600 |
| Net Interest Income | $92,600 |
| Non-Interest Revenue | $85,000 |
| Provision for Credit Losses | $10,678 |
| Total Noninterest Expense | $91,797 |
| Net Income | $58,471 |
| Diluted EPS | $19.75 |

### Balance Sheet
| Line Item | Value |
|-----------|-------|
| Total Assets | $4,000,000 ($4.0 trillion) |
| Total Deposits | ~$2,400,000 |
| Total Stockholders' Equity | $345,000 |
| Common Equity | ~$320,000 |
| Tangible Common Equity | ~$280,000 |

### Regulatory Capital
| Metric | Value |
|--------|-------|
| CET1 Capital Ratio | 15.7% |
| Tier 1 Capital Ratio | 17.1% |
| Total Capital Ratio | 18.5% |

## Expected Bank Ratios

### Profitability Ratios
| Ratio | Formula | Calculation | Expected Value |
|-------|---------|-------------|----------------|
| Return on Equity (ROE) | Net Income / Avg Shareholders' Equity | 58,471 / 325,000 | **18.0%** |
| Return on Assets (ROA) | Net Income / Avg Total Assets | 58,471 / 3,900,000 | **1.50%** |
| Return on Tangible Common Equity (ROTCE) | Net Income / Avg TCE | - | **22.0%** |
| Net Interest Margin (NIM) | Net Interest Income / Avg Earning Assets | - | **2.6%** |

### Efficiency Ratios
| Ratio | Formula | Calculation | Expected Value |
|-------|---------|-------------|----------------|
| Efficiency Ratio | Noninterest Expense / Revenue | 91,797 / 177,600 | **51.7%** |

### Credit Quality
| Metric | Expected Value |
|--------|----------------|
| Net Charge-Off Rate (Card) | 3.34% |
| Allowance for Credit Losses | ~$25,000M |

## Expected Key Insights

1. **Industry-Leading Returns**: 18% ROE and 22% ROTCE rank among the best in banking
2. **Scale Advantages**: $4 trillion in assets provides unmatched diversification
3. **Strong Capital Position**: 15.7% CET1 well above regulatory minimums (~10.5%)
4. **Diversified Revenue**: Balanced between consumer banking, investment banking, and asset management

## Expected Key Risks

| Severity | Risk |
|----------|------|
| 🟡 IMPORTANT | Credit normalization - card charge-offs increasing from historic lows |
| 🟡 IMPORTANT | Regulatory capital requirements may increase |
| 🟢 STRATEGIC | Interest rate sensitivity if Fed cuts rates aggressively |
| 🟢 STRATEGIC | Competition from fintech in consumer banking |

---

# How to Use These Test Cases

## For Evaluating Your Agent

### Step 1: Input Test
Pass the raw financial data to your agent and ask it to analyze the company.

### Step 2: Compare Ratio Accuracy
Check if the agent's calculated ratios match expected values:
- **Within 1%** = Correct
- **Within 5%** = Acceptable
- **More than 5% off** = Error

### Step 3: Score Results

| Metric | How to Score |
|--------|--------------|
| Ratio Accuracy | % of ratios within 1% of expected |
| Insight Quality | Did agent identify key insights? (1-10) |
| Risk Coverage | Did agent identify key risks? (1-10) |
| Client-Ready | Would you send this to a CFO? (Yes/No) |

## Acceptance Criteria by Phase

| Phase | Ratio Accuracy | Insight Score | Client-Ready Rate |
|-------|----------------|---------------|-------------------|
| Phase 2 (Intern) | 60-70% | 5.5/10 | 30-40% |
| Phase 3 (+ Tools) | 80-85% | 7.0/10 | 55-65% |
| Phase 4 (+ Reflection) | 88-92% | 8.0/10 | 70-80% |
| Phase 6 (Multi-Agent) | 92-95% | 8.5/10 | 85-90% |

---

# Data Sources

All data in this document was extracted from:
1. SEC EDGAR 10-K filings
2. Company investor relations websites
3. Financial data aggregators (Yahoo Finance, Simply Wall St)

**Last Updated:** November 2024
