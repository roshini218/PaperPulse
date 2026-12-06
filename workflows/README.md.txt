# PaperPulse

An [n8n](https://n8n.io) workflow that fetches academic papers from **Semantic Scholar** and **arXiv** through a single webhook and returns clean, deduplicated JSON.

You can search by topic, look up a paper by its arXiv ID, or look up a paper by DOI. All modes return the same paper format.

---

## Features

- **Three lookup modes:** topic search, arXiv ID lookup, and DOI lookup
- **Two sources:** topic searches combine Semantic Scholar and arXiv results
- **One output format:** every paper uses the same JSON fields
- **Duplicates removed:** papers with the same title are returned once
- **Quality filter:** papers without an abstract are skipped

---

## How it works

```text
Webhook (POST /scholar)
        │
   Switch Mode ──────────────┬──────────────────┐
        │ topic              │ arxiv_id         │ doi
        ▼                    ▼                  ▼
 ┌──────────────┐   Semantic Scholar    Semantic Scholar
 │ Semantic     │   (by arXiv ID)       (by DOI)
 │ Scholar      │            │                  │
 │ + arXiv      │            │                  │
 └──────┬───────┘            │                  │
   Merge Results             │                  │
        └──────────┬─────────┴──────────────────┘
                   ▼
          Normalize & Dedupe
                   ▼
         Respond to Webhook (JSON)
```

| Node | Purpose |
|------|---------|
| **Webhook** | Accepts `POST` requests at `/scholar` |
| **Switch Mode** | Routes by `body.mode` (`topic`, `arxiv_id`, or `doi`) |
| **Semantic Scholar Search** | Searches papers by keyword (up to 50 results) |
| **ArXiv Search** | Searches arXiv by keyword (up to 20 results) |
| **Semantic by ArXiv ID** | Fetches one paper by arXiv ID |
| **Semantic by DOI** | Fetches one paper by DOI |
| **Merge Results** | Combines both sources for topic searches |
| **Normalize & Dedupe** | Formats results into one schema and removes duplicate titles |
| **Respond to Webhook** | Returns `{ "papers": [...] }` |

---

## Getting started

### 1. Import the workflow

1. In n8n, open **Workflows → Import from File** and select `workflows/paperpulse-workflow.json`.
2. Click **Save**.

### 2. Activate it

Toggle the workflow switch to **Active** in n8n to use the production webhook:

```text
http://localhost:5678/webhook/scholar
```

To test from the editor without activating, click **Execute** and use `/webhook-test/scholar`.

### 3. Optional: Add a Semantic Scholar API key

Without an API key, frequent requests may hit Semantic Scholar's public `429 Too Many Requests` rate limit.

1. Request a free key at <https://www.semanticscholar.org/product/api#api-key-form>.
2. In n8n, create a **Header Auth** credential (`x-api-key`) and attach it to the three Semantic Scholar nodes (never commit API keys to Git).

---

## Usage

### Topic search

```bash
curl -X POST http://localhost:5678/webhook/scholar \
  -H "Content-Type: application/json" \
  -d '{"mode": "topic", "query": "augmented reality education"}'
```

### Lookup by arXiv ID

```bash
curl -X POST http://localhost:5678/webhook/scholar \
  -H "Content-Type: application/json" \
  -d '{"mode": "arxiv_id", "id": "2510.23840"}'
```

### Lookup by DOI

```bash
curl -X POST http://localhost:5678/webhook/scholar \
  -H "Content-Type: application/json" \
  -d '{"mode": "doi", "id": "10.1145/3313831.3376550"}'
```

### PowerShell

```powershell
Invoke-RestMethod -Uri "http://localhost:5678/webhook/scholar" `
  -Method Post -ContentType "application/json" `
  -Body '{"mode": "topic", "query": "augmented reality education"}'
```

---

## Response format

```json
{
  "papers": [
    {
      "id": "[http://arxiv.org/abs/2510.23840v1](http://arxiv.org/abs/2510.23840v1)",
      "title": "Reality Distortion Room: A Study of User Locomotion Responses to Spatial Augmented Reality Effects",
      "abstract": "Reality Distortion Room (RDR) is a proof-of-concept augmented reality system...",
      "year": 2025,
      "citation_count": 0,
      "authors": ["Author One", "Author Two"],
      "keywords": [],
      "source": "arxiv",
      "url": "[http://arxiv.org/abs/2510.23840v1](http://arxiv.org/abs/2510.23840v1)"
    }
  ]
}
```

---

## Built with

- [n8n](https://n8n.io)
- [Semantic Scholar Academic Graph API](https://api.semanticscholar.org/api-docs/graph)
- [arXiv API](https://info.arxiv.org/help/api/index.html)