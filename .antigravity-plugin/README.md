# 刀-Katana Japan Stock Screener

Screen every listed company in Japan (about 3,800) from a conversation: financial conditions, 10-year aggregates, custom formulas, words in annual securities reports, and qualitative judgment from the report text.

## Before you install

- You need a Katana account. Registration is free. Antigravity opens Katana's sign-in page in the browser when the tools connect. No API key is needed.
- Tool calls are limited per day (Japan time): 50 for registered users, 500 on a paid plan.
- `judge_qualitative` is charged to your Katana AI budget. New accounts get a small free allowance; beyond that it needs a paid plan. The other five tools are not charged. See [pricing](https://katanascreener.com/en/pricing/).

## What is included

One hosted MCP server (`https://mcp.katanascreener.com/mcp`) and three skills. The plugin runs no local code.

| Tool | What it does |
|---|---|
| `list_metrics` | Metric keys, names, units, and the syntax for period aggregates and custom formulas |
| `list_preset_screens` | Published screens (Graham, Piotroski, Magic Formula and others) |
| `screen_companies` | Filter all companies by metrics, aggregates, custom formulas, words in annual reports, and share of sales by business |
| `company_financials` | One company's latest metrics and up to 10 fiscal years |
| `read_filing` | Passages from the main sections of one company's latest annual report, in Japanese as filed, and the EDINET link |
| `judge_qualitative` | Judge companies against yes/no questions from their annual reports: pass, review, or fail |

| Skill | Use it to |
|---|---|
| `/screen-by-hypothesis` | Turn an idea or a company profile into conditions and screen the whole market |
| `/verify-with-filings` | Check a shortlist against what the annual reports state |
| `/company-ten-years` | Look at one company over 10 years with its annual report sections |

## Example workflow

1. Ask: "Find companies across Japan growing on data center cooling demand."
2. Antigravity picks the conditions, runs the screen, and shows the matching companies.
3. Ask it to check the shortlist against the annual reports. It asks you before using your AI budget, then shows the passage behind each company that passed.

## Data

The data comes from annual securities reports on EDINET (Financial Services Agency of Japan) and is updated every morning. Price-based metrics are as of each fiscal year end, not current prices.

Katana is for informational purposes only and is not a recommendation or solicitation to buy or sell any securities. Investment decisions are your own responsibility.

[Setup](https://katanascreener.com/en/mcp/) · [Privacy policy](https://katanascreener.com/en/privacy.html) · [Terms](https://katanascreener.com/en/terms.html) · support@katanascreener.com
