# Anthony

**I build Python data pipelines that turn messy data — web pages, PDFs — into clean, structured records.**

Computer Science graduate, working remotely from the UAE. I focus on web scraping, document extraction, and the automation that keeps both running without supervision.

---

## What I build

- **Scrapers that hold up** — pagination, retries with backoff, rate limiting, and normalization designed in from the start, not bolted on after the first failure.
- **Documents into data** — invoices and PDFs parsed into validated fields, each with a confidence score and a review page a human can check.
- **Pipelines that run themselves** — scheduled jobs that keep working when nobody is watching.

## Featured work

### [permit-scraper →](https://github.com/CasperJit/permit-scraper)

A multi-source pipeline that pulls construction permits from New York City and Austin public APIs, normalizes them into one schema, removes duplicates, and renders a self-contained weekly digest.

- **836** commercial projects · **$300M** reported value · **517** contractors
- Date-window pagination so every city covers the same period
- 19 tests · zero third-party dependencies · weekly GitHub Action

### [doc-extract →](https://github.com/CasperJit/doc-extract)

Invoice extraction with per-field confidence and reconciliation. Reads PDFs and text, pulls out the vendor, dates, totals and line items, and flags any document where the numbers don't add up.

- **91%** mean confidence on the sample set · **4/5** documents reconciled
- Catches line-item mismatches instead of returning bad totals
- Own PDF text reader · optional LLM fallback · 24 tests

## Toolbox

`Python` · `Scrapy` · `Selenium` · `BeautifulSoup` · `PDF parsing` · `REST APIs` · `CSV / JSON` · `Git` · `GitHub Actions`

## Work with me

Available for freelance and contract work in scraping, data extraction, and automation.

**[Upwork →](https://www.upwork.com/freelancers/~012784138763b2c1b1)**
