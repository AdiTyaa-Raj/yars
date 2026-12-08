<div align="center">

<img src="logo.svg" width="10%">

# AskRedditAI

**Grounded answers from real Reddit discussions, powered by YARS.**

</div>

AskRedditAI answers questions using Reddit. You ask a question, the backend uses **YARS** to fetch matching Reddit posts and their top-voted comments, and an LLM writes an answer based **only** on what Reddit users wrote. Each claim in the answer cites the thread it came from.

- **Backend:** FastAPI (`src/`) fetches Reddit context with YARS and generates the LLM answer.
- **Frontend:** React + Vite + MUI (`AskRedditAI/`) provides a landing page and a chat page.

## How It Works

```mermaid
flowchart LR
    Q["User question + subreddits"] --> API["GET /api/v1/search/answer"]
    API --> S["YARS search<br/>search_subreddit / search_reddit"]
    S --> D["YARS scrape_post_details<br/>(one call per post)"]
    D --> F["Clean + rank<br/>drop removed/deleted, keep top 10 comments"]
    F --> C["Numbered context JSON"]
    C --> L["LLM via Groq<br/>answer only from context"]
    L --> R["Answer with [1], [2] citations<br/>+ source posts"]
```

1. The user asks a question and picks one or more subreddits, or **All**.
2. YARS searches Reddit for matching posts.
3. For each post, YARS fetches the full thread with its comments.
4. The backend removes deleted content and keeps the highest-scored comments.
5. The posts and comments are numbered and sent to the LLM as context.
6. The LLM answers from that context only and cites sources as `[1]`, `[2]`. The frontend shows the answer next to the source threads.

## How We Use YARS

[YARS (Yet Another Reddit Scraper)](https://github.com/datavorous/yars) is the retrieval layer. It lives in `src/yars/` and reads Reddit's public `.json` endpoints, so **no Reddit API key is needed**. It also sends a random User-Agent with every request and retries `429`/`5xx` responses with exponential backoff.

The backend (`src/app/services/search_service.py`) calls three YARS methods:

| YARS method | Reddit endpoint | What we use it for |
|---|---|---|
| `search_subreddit(subreddit, query, limit, sort="top")` | `/r/{subreddit}/search.json` (limited to that subreddit) | Finding relevant posts in the subreddits the user picked |
| `search_reddit(query, limit)` | `/search.json` (sorted by relevance) | Finding relevant posts across all of Reddit (**All** mode) |
| `scrape_post_details(permalink)` | `{permalink}.json` | Fetching each post's full comment tree |

Minimal example (run from `src/`):

```python
from urllib.parse import urlparse

from yars.yars import YARS

client = YARS()
posts = client.search_subreddit(subreddit="algotrading", query="how to start", limit=5, sort="top")
thread = client.scrape_post_details(urlparse(posts[0]["link"]).path)
print(thread["comments"][:3])
```

See `example/example.py` for the rest of what YARS can do on its own: user activity, subreddit feeds, image download and JSON/CSV export.

## How Reddit User Context Becomes the Answer

The answer comes from what Reddit users actually wrote, meaning post bodies and the highest-voted comments, not from the model's general knowledge.

### 1. Clean the context

`_hydrate_posts_with_top_comments`:

- Drops posts and comments whose body is `[removed]` or whose author is `[deleted]`.
- Sorts each post's comments by score and keeps the **top 10** as `top_comments` (`author`, `body`, `score`).
- Removes the post author from the payload. YARS already cuts the post body (`description`) to 999 characters.
- In subreddit mode, adds a `subreddit` label to each post.

### 2. Build a numbered context list

`_build_context_text` turns every post into one numbered entry and serializes the list as JSON:

```json
[
  {
    "index": 1,
    "subreddit": "algotrading",
    "title": "...",
    "link": "https://www.reddit.com/r/algotrading/comments/...",
    "description": "...",
    "top_comments": [{ "author": "...", "body": "...", "score": 412 }]
  }
]
```

### 3. Generate a grounded answer

`_generate_answer_with_llm` sends the context to an LLM through Groq's OpenAI-compatible API (default model `llama-3.3-70b-versatile`, temperature `0.2`). The system prompt tells the model to:

- answer **only** from the provided context;
- never invent facts, links, users or quotes;
- say clearly when the context is missing or conflicting;
- cite evidence inline as `[1]`, `[2]`, matching each entry's `index`.

### 4. Return the answer with its sources

The API returns the answer together with the exact context it used, so every citation can be checked against the original thread. The frontend renders the answer as Markdown and lists each source post, with its top comments, under **Context Sources**.

### Search Modes

| Mode | Request | YARS call |
|---|---|---|
| All of Reddit | no `subreddit` / `subreddits` | `search_reddit` |
| Single subreddit | `subreddit=algotrading` | `search_subreddit` |
| Multiple subreddits | `subreddits=algotrading&subreddits=quant` (comma-separated also works) | `search_subreddit` once per subreddit, then the results are merged into one context list |

Subreddit names are de-duplicated case-insensitively. `limit` applies **per subreddit**, so two subreddits with `limit=5` can return up to 10 context posts.

### Response Shape

```jsonc
{
  "query": "how to learn algotrading",
  "subreddits": ["algotrading", "quant"],
  "answer": "Start with ... [1] ... [3]",
  "context": [ /* merged source posts, in citation order */ ],
  "context_by_subreddit": {
    "algotrading": [ /* posts */ ],
    "quant": [ /* posts */ ]
  }
}
```

The response also has a `subreddit` field when exactly one subreddit was requested. In **All** mode, `subreddits` is `[]` and `context_by_subreddit` is `{}`.

## Project Structure

```
.
├── src/                                # FastAPI backend
│   ├── main.py                         # App entry, CORS, routers
│   ├── app/api/v1/search.py            # /search and /search/answer routes
│   ├── app/services/search_service.py  # YARS retrieval, context building, LLM answer
│   └── yars/                           # YARS Reddit scraper
├── AskRedditAI/                        # React + Vite + MUI frontend
│   ├── src/pages/ChatPage.jsx          # Question input, subreddit picker, results
│   ├── src/services/api.js             # Calls /search/answer
│   └── subreddits.json                 # Subreddit picker options
└── example/example.py                  # Standalone YARS usage
```

## Backend Setup (FastAPI)

1. Install dependencies (from repo root):

```bash
uv sync --project src
```

2. Configure backend env in root `.env`:

```bash
GROK_API_KEY=your_groq_api_key
# Optional
GROK_MODEL=llama-3.3-70b-versatile
# Optional: comma-separated frontend origins
CORS_ALLOW_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

> The variables are named `GROK_*`, but the key is a **Groq** API key (`https://api.groq.com`).

3. Run backend:

```bash
uv run --project src uvicorn main:app --app-dir src --host 0.0.0.0 --port 8005 --reload
```

Backend base URL: `http://localhost:8005`

## Frontend Setup (React + Vite)

1. Go to frontend directory:

```bash
cd AskRedditAI
```

2. Install dependencies:

```bash
npm install
```

3. Create env file:

```bash
cp .env.example .env
```

4. Set API endpoint in `AskRedditAI/.env`:

```bash
VITE_API_BASE_URL=http://localhost:8005/api/v1
```

5. Start frontend:

```bash
npm run dev
```

Frontend URL: `http://localhost:5173`

## API Endpoints

- `GET /health`
- `GET /api/v1/health/ping`
- `GET /api/v1/search?query=...&subreddit=...&limit=5`: raw YARS posts with `top_comments`, no LLM call
- `GET /api/v1/search/answer?query=...&limit=5`: grounded answer from all of Reddit
- `GET /api/v1/search/answer?query=...&subreddit=...&limit=5`: grounded answer from one subreddit
- `GET /api/v1/search/answer?query=...&subreddits=programming&subreddits=algotrading&limit=5`: grounded answer from several subreddits

### Examples

```bash
curl "http://localhost:8005/api/v1/search/answer?query=how%20to%20learn%20algotrading&limit=5"
```

```bash
curl "http://localhost:8005/api/v1/search/answer?query=how%20to%20learn%20algotrading&subreddit=algotrading&limit=5"
```

```bash
curl "http://localhost:8005/api/v1/search/answer?query=how%20to%20learn%20algotrading&subreddits=algotrading&subreddits=quant&limit=5"
```

## Notes

- If the frontend calls the backend directly (`localhost:5173` -> `localhost:8005`), CORS must allow the frontend origin. Set it with `CORS_ALLOW_ORIGINS`.
- Each answer request makes one Reddit search call per subreddit plus one call per post. For example, 3 subreddits with `limit=5` means up to 18 Reddit requests. Heavy use can hit Reddit rate limits. YARS supports proxies through `YARS(proxy=...)` if needed.

## Credits

The Reddit scraping layer is [YARS](https://github.com/datavorous/yars) by datavorous and contributors. This project is a fork that adds the AskRedditAI API and frontend on top of it.
