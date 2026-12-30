# Magi 3 API — Waitlist and Developer Guide

[![Powered by MuAPI](https://img.shields.io/badge/Powered%20by-MuAPI-6366f1?style=flat-square)](https://muapi.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Status:** Magi 3 is **not available**. Sand AI has not announced a Magi 3 model, release date, specs or pricing, and MuAPI has no Magi 3 endpoint. Join the [Magi 3 waitlist](https://muapi.ai/magi-3) to hear if that changes.

This repository tracks **Magi 3 API** availability on [MuAPI](https://muapi.ai/magi-3). The code below runs against the live **Magi 2** API, so you can build the integration now.

## What works today

| Model | Status | Where |
| --- | --- | --- |
| Magi 3 | Not announced | [Waitlist](https://muapi.ai/magi-3) |
| Magi 2.5 | On MuAPI | [muapi.ai/magi-2.5](https://muapi.ai/magi-2.5) |
| Magi 2 | On MuAPI | [muapi.ai/magi-2](https://muapi.ai/magi-2): `magi-2-text-to-video`, `magi-2-image-to-video`, `magi-2-reference-to-video` |

## Quick start (Magi 2)

Get a key at [muapi.ai/access-keys](https://muapi.ai/access-keys). Generations are billed to your MuAPI account.

```bash
pip install requests
export MUAPI_API_KEY=your_key
```

```python
import os, time, requests

BASE = "https://api.muapi.ai/api/v1"
HEADERS = {"x-api-key": os.environ["MUAPI_API_KEY"], "Content-Type": "application/json"}

r = requests.post(f"{BASE}/magi-2-text-to-video", headers=HEADERS, json={
    "prompt": "A lighthouse keeper climbs a spiral staircase with a lantern during a storm, cinematic lighting",
    "duration": 5, "aspect_ratio": "16:9", "generate_audio": True,
}, timeout=60)
r.raise_for_status()
request_id = r.json()["request_id"]

while True:
    res = requests.get(f"{BASE}/predictions/{request_id}/result", headers=HEADERS, timeout=60).json()
    if res["status"] in ("completed", "failed"):
        break
    time.sleep(5)

if res["status"] == "failed":
    raise SystemExit(res.get("error", "generation failed"))
print(res["outputs"][0])
```

## FAQ

**Is the Magi 3 API available?** No. Neither Sand AI nor MuAPI offers Magi 3.

**When is the Magi 3 release date?** None has been announced.

**What does the Magi 3 API cost?** No pricing has been announced.

**What should I use instead?** [Magi 2.5](https://muapi.ai/magi-2.5) or [Magi 2](https://muapi.ai/magi-2).

## Related projects

- [Magi 3 waitlist](https://muapi.ai/magi-3)
- [magi-3-mcp](https://github.com/Anil-matcha/magi-3-mcp) — MCP server (runs Magi 2 today)
- [magi-3-comfyui](https://github.com/Anil-matcha/magi-3-comfyui) — ComfyUI nodes (runs Magi 2 today)
- [n8n-nodes-magi3](https://github.com/Anil-matcha/n8n-nodes-magi3) — n8n node (runs Magi 2 today)
- [Magi-2.5-API](https://github.com/Anil-matcha/Magi-2.5-API)
- [Magi-2-API](https://github.com/Anil-matcha/Magi-2-API)
- [MuAPI video generation guide](https://muapi.ai/docs/video-generation)
- [awesome-ai-video-models](https://github.com/Anil-matcha/awesome-ai-video-models)

## License

MIT. See [LICENSE](LICENSE).

## Hugging Face

- [Magi 3 API on Hugging Face](https://huggingface.co/Muapi/Magi-3-API)
