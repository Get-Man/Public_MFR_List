# Public_MFR_List

Nightly mirror of the Ethiopian Ministry of Health **Master Facility Registry
(MFR)** into a Google Sheet. `main.py` scans the public registry index, downloads
the full profile of every facility, and rewrites the `MFR` worksheet, keeping the
existing column order.

## How it runs

`.github/workflows/sync.yml` runs the script twice a day (`00:00` and `12:00`
UTC) and can also be started by hand from **Actions → 12-Hour MFR to Google
Sheets Sync → Run workflow**.

## Required setup

1. **Repository secret** `GOOGLE_CREDENTIALS_JSON` — the full service-account
   key JSON (the same file you would download from Google Cloud). Add it under
   **Settings → Secrets and variables → Actions**. Without it the job stops
   immediately with a `Missing GOOGLE_CREDENTIALS_JSON secret` error.
2. **Share the target spreadsheet** with the service account's `client_email`
   (send it as an *Editor*). The sheet id lives in `SHEET_ID` at the top of
   `main.py`.

## Reliability behaviour

The MFR public API is unstable: a request can answer **HTTP 200** with
`{"result":1,"message":"The registry is temporarily unavailable.","model":null}`.
The script therefore:

- retries each index page and each facility profile, then runs a slower rescue
  pass for anything still failing;
- aborts **before writing** if any profile is still missing, so the sheet is
  never half-written;
- aborts if the index scan collects less than 95% of the API's own `totalCount`;
- falls back to the facility ids already in the sheet, and posts a warning, when
  the registry index itself is down. New facilities cannot be discovered in that
  mode, but existing rows stay fresh.

## Local run (optional)

```bash
pip install -r requirements.txt
export GOOGLE_CREDENTIALS_JSON="$(cat service-account.json)"
python main.py
```
