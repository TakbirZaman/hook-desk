# Five-minute demo

A reproducible walkthrough for a screen recording or a live call. It shows the three things buyers care about: fast acknowledgement, duplicate suppression and automatic retry after a failure.

## Setup

```bash
uv sync
cp .env.example .env
```

Set in `.env`:

```dotenv
HOOKDESK_WEBHOOK_SECRET=demo_secret_change_me_123
HOOKDESK_ADMIN_TOKEN=demo_admin_token_change_me_456
HOOKDESK_FORWARD_URL=http://127.0.0.1:8788/sink
HOOKDESK_MAX_ATTEMPTS=4
HOOKDESK_BACKOFF_BASE_S=0.3
HOOKDESK_BACKOFF_CAP_S=1
```

Terminal A — start the gateway:

```bash
uv run uvicorn hookdesk.main:create_app --factory --port 8787
```

Terminal B — a target that fails twice, then succeeds (save as `sink.py`; not part of the product):

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json

calls = 0

class H(BaseHTTPRequestHandler):
    def do_POST(self):
        global calls
        calls += 1
        self.rfile.read(int(self.headers.get("Content-Length", "0")))
        if calls <= 2:
            self.send_response(503); self.end_headers(); self.wfile.write(b"down"); return
        self.send_response(200); self.send_header("Content-Type", "application/json"); self.end_headers()
        self.wfile.write(json.dumps({"ok": True}).encode())
    def log_message(self, *a): pass

HTTPServer(("127.0.0.1", 8788), H).serve_forever()
```

```bash
python sink.py
```

## Script

1. Health check (0:00)

   ```bash
   curl -s localhost:8787/health
   # {"status":"ok"}
   ```

2. Send an event (0:20). Expect `202` in well under a second.

   ```bash
   uv run hookdesk-send stripe '{"order":1001,"amount":49}' --event-id evt_ord_1001 --url http://127.0.0.1:8787
   # 202 {"status":"accepted","id":"evt_ord_1001"}
   ```

3. Send it again (0:50). Expect `200 duplicate` and no second delivery.

   ```bash
   uv run hookdesk-send stripe '{"order":1001,"amount":49}' --event-id evt_ord_1001 --url http://127.0.0.1:8787
   # 200 {"status":"duplicate","id":"evt_ord_1001"}
   ```

4. Watch the retry (1:10). The sink returned 503 twice. Show the event:

   ```bash
   curl -s -H "Authorization: Bearer $HOOKDESK_ADMIN_TOKEN" localhost:8787/events | python -m json.tool
   ```

   Point at `attempts: 2` and `last_error: "target returned HTTP 503"` on a `done` event.

5. Stats (1:40):

   ```bash
   curl -s -H "Authorization: Bearer $HOOKDESK_ADMIN_TOKEN" localhost:8787/stats
   # {"pending":0,"processing":0,"done":1,"dead":0}
   ```

6. Optional — dead-letter queue (2:10). Stop the sink, send an event, let it exhaust attempts, then show `status: dead`, restart the sink and call:

   ```bash
   curl -s -X POST -H "Authorization: Bearer $HOOKDESK_ADMIN_TOKEN" localhost:8787/events/<id>/retry
   ```

7. Close on the Swagger UI at `http://127.0.0.1:8787/docs` (3:00). Everything in the screenshots is the real API.

## Recording notes

- 1280×720 or larger, 30 fps; zoom the terminal to about 16–18 px so text is readable on a phone.
- Use a clean shell with no tokens in the prompt, and never show `.env` values.
- Keep the whole clip under 90 seconds for Product Hunt; a 3-minute cut works for the listing.
- Do not show the `Authorization` header value; use a short variable like `$HOOKDESK_ADMIN_TOKEN`.
