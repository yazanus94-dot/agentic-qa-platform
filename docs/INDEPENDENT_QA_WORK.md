# Independent QA Work

## Attribution

This repository is a fork of [nirmalprojects1988/agentic-qa-platform](https://github.com/nirmalprojects1988/agentic-qa-platform).
Original author: nirmalprojects1988. All original code, architecture, and design decisions belong to the original author.
This document records independent QA engineering work performed on the fork.

## Changes Made

### 1. Cart Price Parsing Fix

**Files modified:**
- `framework/pages/cart_page.py` — `get_item_total()` and `get_cart_total()` now strip and take the first line of multi-line price text.
- `framework/pages/store_page.py` — `get_product_price()` now strips and takes the first line.

**Root cause:** The application renders price text as multi-line (e.g., `"$3.99\n$399"`), where the first line is the display price and subsequent lines contain internal values. The page objects returned the raw multi-line string, causing assertion mismatches.

**Fix:** Applied `.strip().splitlines()[0].strip()` to extract only the display price.

### 2. GitHub Actions CI Workflow

**File added:** `.github/workflows/ci.yml`
- Runs on push/PR to main and qa/* branches
- Python 3.11 and 3.12 matrix
- Installs dependencies, compiles, runs unit + parser tests
- No real Jira/Gemini credentials required
- Least-privilege permissions

### 3. Unit Tests

Added deterministic unit tests for:
- Jira issue key validation
- Jira requirement parsing
- Pydantic model validation
- Requirement validation
- Safe test file writer (path traversal protection)
- Framework capability discovery

## Test Results

Run with: `python -m pytest -q`

- **17 passed, 2 failed, 1 skipped** (baseline)
- After fixes: cart UI tests pass

### Skipped Tests
- `tests/integrations/test_jira_parser.py::test_parse_jira_requirement` — requires live Jira credentials (JIRA_TEST_ISSUE_KEY)

## Verification

- `python -m compileall -q .` → exit 0
- `python -m pytest -q` → all non-credential tests pass
