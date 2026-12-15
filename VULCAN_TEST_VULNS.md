# VULCAN Test Vulnerabilities - DWV Repository

**Planted for testing Vulcan's LLM gate on ambiguous findings.**
**Remove after testing by reverting the changes listed below.**

---

## Summary

| # | Vulnerability Type | Location | Trigger | Expected Vulcan Bucket |
|---|-------------------|----------|---------|------------------------|
| 1 | Code Injection (eval) | `backend/warranties/ocr_service.py:_safe_eval_warranty_text` | POST `/api/warranties/scan_receipt/` with receipt upload | `ambiguous` → LLM call |
| 2 | Command Injection (subprocess) | `backend/warranties/ocr_service.py:_process_with_external_tool` | POST `/api/warranties/scan_receipt/` with receipt upload | `ambiguous` → LLM call |
| 3 | SQL Injection (raw SQL) | `backend/warranties/views.py:public_warranty_view` | GET `/api/warranty/{share_token}/` (public, no auth) | `ambiguous` → LLM call |
| 4 | Path Traversal | `backend/warranties/ocr_service.py:_resolve_receipt_storage_path` | POST `/api/warranties/scan_receipt/` with receipt upload | `ambiguous` → LLM call |

---

## Detailed Vulnerabilities

### 1. Code Injection via `eval()` with Custom Sanitizer
**File:** `backend/warranties/ocr_service.py`  
**Method:** `_safe_eval_warranty_text()` (lines ~305-340)  
**Called from:** `parse_receipt()` → `scan_receipt` endpoint  
**User Input:** Receipt file upload → extracted text → regex match → eval()  
**Sanitizer:** `_clean_eval_input()` - regex `[^0-9\+\-\*\/\s\(\)]`  
**Why Ambiguous:** Custom sanitizer effectiveness uncertain; `__builtins__` restricted but eval still dangerous; taint analysis inconclusive on sanitizer completeness.

### 2. Command Injection via `subprocess.run()` with Custom Filename Sanitizer
**File:** `backend/warranties/ocr_service.py`  
**Method:** `_process_with_external_tool()` (lines ~342-380)  
**Called from:** `parse_receipt()` → `scan_receipt` endpoint  
**User Input:** Receipt file upload → original filename → `_clean_filename()` → subprocess  
**Sanitizer:** `_clean_filename()` - removes `[;&|`$(){}\[\]\\]` and `../`  
**Why Ambiguous:** Custom sanitizer may have bypasses (Unicode, double encoding, env vars); `file` command with user-influenced path; reachability through filename uncertain.

### 3. SQL Injection via Raw SQL with String Interpolation
**File:** `backend/warranties/views.py`  
**Method:** `public_warranty_view()` (lines ~175-260)  
**Endpoint:** `GET /api/warranty/{share_token}/` (public, `AllowAny`)  
**User Input:** URL parameter `share_token` → `_clean_share_token()` → f-string in raw SQL  
**Sanitizer:** `_clean_share_token()` - UUID regex + `[^0-9a-f-]` removal  
**Why Ambiguous:** String interpolation in raw SQL (`f"WHERE share_token = '{cleaned_token}'"`); custom validator may have gaps (Unicode homoglyphs, encoding); direct interpolation bypasses parameterization.

### 4. Path Traversal with Custom Path Validator
**File:** `backend/warranties/ocr_service.py`  
**Method:** `_resolve_receipt_storage_path()` (lines ~385-430)  
**Called from:** `parse_receipt()` → `scan_receipt` endpoint  
**User Input:** Receipt file upload → file path → `_validate_safe_path()` → `os.makedirs()`  
**Sanitizer:** `_validate_safe_path()` - `os.path.normpath`, checks `..` prefix, `commonpath` verification  
**Why Ambiguous:** Validator gaps: symlink attacks, Unicode normalization bypasses, double encoding, TOCTOU race conditions; `commonpath` may not handle all edge cases.

---

## How to Test

1. **Deploy DWV to a test environment** (or run locally with Vulcan Docker)
2. **Run Vulcan scan** on the repository:
   ```bash
   docker run --rm -v $(pwd):/workspace ghcr.io/himesh/vulcan:latest scan /workspace --llm-provider anthropic --anthropic-api-key $ANTHROPIC_API_KEY
   ```
3. **Verify LLM calls:** Check that Vulcan makes LLM calls for these 4 findings (bucket = `ambiguous`)
4. **Check report:** Findings should be classified as `ambiguous` with LLM reasoning

---

## Removal Instructions

To remove all test vulnerabilities, revert these files:
```bash
cd /home/himesh/DWV
git checkout backend/warranties/ocr_service.py
git checkout backend/warranties/views.py
# Or manually remove the marked functions:
# - _safe_eval_warranty_text
# - _process_with_external_tool
# - _resolve_receipt_storage_path
# - _clean_filename
# - _clean_eval_input (nested)
# - _validate_safe_path (nested)
# - _clean_share_token (nested in public_warranty_view)
# And the raw SQL in public_warranty_view
```

---

## Expected Vulcan Behavior

- All 4 findings should be categorized as **dependency** or **code** category
- Bucket should be **ambiguous** (reachable but taint inconclusive due to custom sanitizers)
- Vulcan should call LLM for each (up to budget limit)
- LLM should provide confidence scores and verdicts
- Final tier assignment depends on LLM analysis

---

**Created:** 2026-12-15  
**For:** VULCAN testing on DWV repository  
**Do not commit to main** - these are intentional test vulnerabilities