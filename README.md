# OpenAI API Scanner

Scan GitHub code search results for exposed OpenAI API keys, verify whether they still work, and record the findings in a local SQLite database.

## How it works

- Builds GitHub code-search queries from regex patterns in `src/configs.py` (new OpenAI key formats), common language filters, and file path filters.
- Launches Chrome via Selenium, logs in to GitHub (cookie-based session), iterates every search results page, and expands code snippets to capture full keys when necessary.
- Stores each discovered key and status in `github.db`; URLs already visited are cached to avoid reprocessing.
- Verifies candidate keys concurrently by making a minimal `chat.completions` call with the leaked key itself (no user key is needed) using the OpenAI Python SDK.

```mermaid
graph TD
    A[Start] --> B[Load Configurations];
    B --> C{Cookies Exist?};
    C -- No --> D[Login to GitHub];
    C -- Yes --> E[Load Cookies];
    D --> E;
    E --> F[Build Search Queries];
    F --> G[Iterate Queries];
    G --> H[Search GitHub];
    H --> I{Rate Limit?};
    I -- Yes --> J[Wait & Retry];
    J --> H;
    I -- No --> K[Extract Code & URLs];
    K --> L{Found URLs?};
    L -- Yes --> M[Visit URL & Extract];
    L -- No --> N[Process Code Snippets];
    M --> O[Collect API Keys];
    N --> O;
    O --> P["Validate Keys (Concurrent)"];
    P --> Q[Save to Database];
    Q --> R{More Queries?};
    R -- Yes --> G;
    R -- No --> S[End];
```

## Prerequisites

- Python 3.10+ (tested with Python 3.12).
- Google Chrome installed locally.
- Matching ChromeDriver available on `PATH` (Selenium 4 can auto-download if Chrome is recent).
- A GitHub account with search access; login is performed interactively in the browser window.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
```

## Running the scanner

From the repo root:

```bash
python src/main.py
```

You will be prompted to log in to GitHub on the opened Chrome window the first time. Successful login saves cookies to `cookies.pkl` for reuse.

### CLI options

- `--from-iter N` — resume search starting at query index N (used with the `.progress.txt` checkpoint).
- `--debug` — enable verbose logging.
- `-ceko`, `--check-existed-keys-only` — skip GitHub searching; only recheck statuses of keys already in the database.
- `-ciq`, `--check-insuffcient-quota` — recheck keys whose last status was `insufficient_quota`.
- `-k`, `--keywords ...` — override keyword list (currently not applied to queries but accepted for future use).
- `-l`, `--languages ...` — override language filters used in GitHub search queries.

### Typical flows

- Fresh scan: `python src/main.py`
- Resume after interruption: `python src/main.py --from-iter 120`
- Re-validate stored keys only: `python src/main.py -ceko`
- Refresh keys that previously hit quota limits: `python src/main.py -ciq`

## Data produced

- `github.db` — SQLite database with tables:
  - `APIKeys(apiKey, status, lastChecked)`
  - `URLs(url, key)` — tracks expanded file pages to avoid repeat visits
- `.progress.txt` — last processed query index and timestamp for resume
- `cookies.pkl` — GitHub session cookies for Selenium login persistence

### Status values

- `yes` — key responded successfully to a minimal chat completion
- `insufficient_quota` — OpenAI reported the key has no remaining quota
- `invalid_api_key` / `invalid_api_key_format` — OpenAI rejected the key
- `rate_limit_exceeded` — verification hit a rate limit (retry later)
- `Unknown Error` — unexpected exception during verification

## Tuning search parameters

- Regexes for current OpenAI key formats live in `src/configs.py` (`REGEX_LIST`). Adjust or add patterns as formats change.
- Language filters (`LANGUAGES`) and path filters (`PATHS`) can be expanded to narrow or widen GitHub search results.
- Keywords are accepted via CLI but currently unused in query strings; they are kept for future relevance filtering.

## Operational cautions

- Heavy concurrent verification (`ThreadPoolExecutor` with 10 workers) can trigger OpenAI rate limits; consider lowering concurrency if you see many `rate_limit_exceeded` results.
- Deduplication rewrites the `APIKeys` table; avoid interrupting the process while it runs to prevent data loss.
- Keys are stored in plaintext and echoed to the terminal; run the tool only on systems you control and avoid recording sessions.
- Use responsibly: respect GitHub Terms of Service and applicable laws; only scan and validate with proper authorization.

## Troubleshooting

- Selenium cannot start ChromeDriver: ensure Chrome is installed and `chromedriver` version matches; set `PATH` accordingly.
- Immediate GitHub login failure: delete `cookies.pkl` and rerun to force a fresh login.
- Too many `rate_limit_exceeded`: rerun with fewer workers (edit `check_api_keys_and_save` in `src/main.py`) or wait before retrying.
- SQLite is locked or corrupted: stop the scanner, back up `github.db`, then rerun; the schema will be recreated if missing.

## Project structure

```
src/
  main.py        # CLI entrypoint and GitHub crawling logic
  configs.py     # Regex patterns, language/path filters
  manager.py     # Progress, cookie, and SQLite helpers
  utils.py       # OpenAI key verification helper
requirements.txt
```
