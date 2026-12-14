# NetPulse API

A FastAPI service that turns a network measurement CSV into a saved report. The **[full NetPulse project](https://github.com/zhijie-yuan/NetPulse-app)** includes the React dashboard, an annotated sample and setup instructions for both services.

[API source](backend/app/main.py) · [Test cases](backend/tests/test_api.py) · [Example CSV](https://github.com/zhijie-yuan/NetPulse-app/blob/main/NetPulse-GitHub-upload/frontend/public/sample-network.csv)

## Try the API

Use Python 3.11 or newer. From the repository root, create a virtual environment and start the server.

```sh
cd backend
python -m venv .venv
# macOS or Linux
source .venv/bin/activate
# For Windows PowerShell, use .\.venv\Scripts\Activate.ps1 instead
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open [the API docs](http://127.0.0.1:8000/docs). Download the example CSV and upload it using the `file` field in `POST /api/analyses`. The response should contain 12 rows, a maximum latency of 42 ms and an average download speed of 227.5 Mbps.

| Request | Result |
| --- | --- |
| `GET /api/health` | Check that the local server responds. |
| `POST /api/analyses` | Validate the CSV and save the summary and normalized records together. |
| `GET /api/analyses` | List the latest 100 uploads, newest first. |
| `GET /api/analyses/{id}` | Reopen an analysis from SQLite, or return 404 for an unknown ID. |

## Verify the failure path

Change one packet loss value to `101` and upload the edited CSV. The API should return **422** and the previous history should be unchanged. Files larger than 5 MiB return **413**.

With the virtual environment active, run `python -m pytest -q` in `backend`. The tests use temporary databases to check invalid inputs, summary statistics, row limits and persistence after restart.

This service is intended for local use. It has no authentication layer.
