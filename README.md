# NURES News Post Builder

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688.svg)](https://fastapi.tiangolo.com)
[![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini%20Flash-orange.svg)](https://ai.google.dev/)
[![WordPress](https://img.shields.io/badge/CMS-WordPress%20REST%20API-21759b.svg)](https://developer.wordpress.org/rest-api/)
[![Microsoft Teams](https://img.shields.io/badge/Chat-Microsoft%20Teams-6264A7.svg)](https://www.microsoft.com/en-us/microsoft-teams/)
[![Deployed on Render](https://img.shields.io/badge/Deploy-Render%20Free%20Tier-46E3B7.svg)](https://render.com)
[![Tests Passing](https://img.shields.io/badge/Tests-87%20Passed-brightgreen.svg)](#testing--code-quality)

An intelligent, channel-agnostic application that converts news article links into live, ready-to-publish WordPress posts. Features Google Gemini LLM generation, an automated WordPress media picker, clean semantic web sessions, and full **Microsoft Teams** chatbot integration.

---

## 🌟 Key Features

* **Multi-Channel Architecture:** Use it from your desktop browser or entirely from your phone via **Microsoft Teams** chat.
* **AI-Powered Suggestions (Google Gemini):** Generates 3 distinct, editorially rigorous headlines and 1–2 sentence descriptions. Automatic de-duplication when requesting more rounds.
* **Microsoft Teams Integration (`@NewsBot`):**
  * Interactive **Adaptive Cards** displaying all options, top recommendation badges, and featured media previews.
  * Direct in-chat publishing (`@NewsBot publish`) with live permalink feedback.
  * Flexible option selection (`@NewsBot publish <id> H2 D3`).
  * Automatic link extraction even when Teams formats URLs into hyperlinked titles.
  * Wake-up command (`@NewsBot wake`) for cloud instances running on free tiers.
* **Direct Live WordPress Publishing:**
  * Publishes live directly to WordPress (`https://nudvnures.wpenginepowered.com`) under **Category 31 (`news`)**.
  * Pre-publish verification modal and immediate permalink display.
  * Idempotency protection to prevent duplicate posts.
* **WordPress Featured Image Selector:**
  * Automatically detects NIH notices and selects the official **NIH Logo (`#4732`)**.
  * Falls back to high-resolution default clinical research media (`#4749`).
  * Visual media picker to select from recent WordPress uploads (`News_Item_*`).
* **Clean Semantic Web Interface:**
  * Modern, cookie-backed web session URLs (no long UUIDs in the address bar).
  * 1-Click quick publish button from chat cards.
  * Immediate task cancellation controls to halt in-flight API or AI requests.
* **Hexagonal Architecture:** Pure core domain logic decoupled from web frameworks, LLM providers, and WordPress APIs.

---

## 🚀 Two Ways to Use

### 1. In Microsoft Teams (Mobile & Desktop Chat)

Simply mention `@NewsBot` in your designated Teams channel:

```
@NewsBot https://grants.nih.gov/grants/guide/notice-files/NOT-OD-26-131.html
```

NewsBot immediately replies with an interactive Adaptive Card showing:
* **All 3 Headline Options** (with ⭐ **[Top Pick]** highlighted)
* **All 3 Description Options** (with ⭐ **[Top Pick]** highlighted)
* **Featured Image Preview** (e.g. NIH Logo)
* **In-Chat Command Cheat Sheet**
* **1-Click Action Buttons** (`[ 🚀 1-Click Publish ]` & `[ 🎨 Select in Browser ]`)

#### In-Chat Commands Reference

| Command | Action |
|---|---|
| `@NewsBot https://...` | Paste any article URL to generate options card |
| `@NewsBot publish` | Publishes the top recommended picks of your latest session |
| `@NewsBot publish <id>` | Publishes the top recommended picks for a specific session ID |
| `@NewsBot publish <id> H2 D3` | Publishes custom chosen options (Headline #2 and Description #3) |
| `@NewsBot more` | Generates 3 additional headlines and descriptions (H4–H6, D4–D6) |
| `@NewsBot more headlines` | Generates 3 additional headlines only |
| `@NewsBot more descriptions` | Generates 3 additional descriptions only |
| `@NewsBot wake` | Wakes up a sleeping server instance or checks if ready |
| `@NewsBot cancel` | Cancels the active session |
| `@NewsBot help` | Displays the help and command guide |

---

### 2. In the Web Interface (Visual Browser Workflow)

1. Open **[http://127.0.0.1:8000](http://127.0.0.1:8000)** (or your live Render URL).
2. **Submit:** Paste any article link (or raw text).
3. **Options:** Select your preferred headline and description via radio buttons, or edit the text directly in the custom input boxes. Click **+ More Options** to accumulate more choices.
4. **Featured Image:** Choose between the auto-detected NIH Logo, the clinical research default, or custom uploaded media.
5. **Preview:** Review the post layout, category (`News [31]`), and source attribution.
6. **Publish:** Click **Confirm & Publish Live** &rarr; view the live post on WordPress immediately via the permalink button!

---

## 🏗️ Architecture & Clean Design

The project strictly adheres to **Hexagonal (Ports & Adapters) Architecture**:

```
src/news_post_builder/
  core/           # Domain models, state machine, service layer, and ports
                  # (Zero framework or external SDK dependencies)
  adapters/       # External integrations:
                  #   - fetcher: SSRF-protected streaming HTTP client
                  #   - extractor: Trafilatura HTML & article extractor
                  #   - llm: Google Gemini provider with prompt manager & model fallback
                  #   - media_provider: WordPress media library search & picker
                  #   - publishers: WordPress REST publisher & Dry-Run file saver
                  #   - repository: SQLite WAL-mode session persistence (./data/app.db)
                  #   - payload_builder: Verified WordPress post layout builder
  web/            # FastAPI app, semantic routes, Teams webhook handler, and templates
prompts/          # Versioned prompt templates (generate_v1.md)
tests/            # 87 offline, isolated unit and integration tests
```

### State Machine Lifecycle

```
NEW --submit(url|text)--> FETCHING
FETCHING --ok--> OPTIONS_READY
FETCHING --fail--> FETCH_FAILED   (shows specific reason; offers direct paste fallback)
OPTIONS_READY --more(headlines|descriptions|both)--> OPTIONS_READY   (accumulates options)
OPTIONS_READY --select(headline, description, media)--> PREVIEW
PREVIEW --edit / back--> OPTIONS_READY
PREVIEW --confirm--> DONE   (publishes live to WordPress with permalink)
ANY STATE --cancel--> CANCELLED
```

---

## ☁️ Free Cloud Deployment (Render)

The application is pre-configured for **Render's Free Web Service tier** via `render.yaml`, `Procfile`, and `.python-version`.

### 1-Click Deployment Steps

1. Push this repository to your GitHub account.
2. Sign in to [Render](https://render.com) using your GitHub account.
3. Click **+ New** &rarr; **Web Service** &rarr; select this repository (`NURES_News_Builder`).
4. Configure the settings:
   * **Language:** `Python 3`
   * **Build Command:** `pip install --upgrade pip && pip install .`
   * **Start Command:** `uvicorn news_post_builder.web.app:app --host 0.0.0.0 --port $PORT`
   * **Instance Type:** `Free`
5. Under **Environment Variables**, add:
   * `APP_ENV` = `production`
   * `APP_BASE_URL` = `https://your-app-name.onrender.com`
   * `LLM_PROVIDER` = `gemini`
   * `LLM_MODEL` = `gemini-3.5-flash-lite`
   * `LLM_API_KEY` = *(Your Google Gemini API key)*
   * `WP_PUBLISH_ENABLED` = `true`
   * `WP_POST_STATUS` = `publish`
   * `WP_NEWS_CATEGORY_ID` = `31`
   * `WP_BASE_URL` = `https://nudvnures.wpenginepowered.com`
   * `WP_USERNAME` = `gbidani`
   * `WP_APP_PASSWORD` = *(Your WordPress application password without spaces)*
   * `TEAMS_WEBHOOK_SECRET` = *(Token obtained from Microsoft Teams in the next section)*
6. Click **Deploy Web Service**.

---

## 💬 Microsoft Teams Webhook Setup

1. Open **Microsoft Teams** &rarr; navigate to your private team or channel.
2. Click **`...` (More options)** next to the team name &rarr; select **Manage team** &rarr; **Apps** tab.
3. In the bottom-right corner, click **Create an outgoing webhook**:
   * **Name:** `NewsBot`
   * **Callback URL:** `https://your-app-name.onrender.com/api/webhooks/teams`
   * **Description:** `Converts news article links into WordPress posts`
4. Click **Create**.
5. Copy the generated **Security Token** (ends in `=`) and paste it into Render as `TEAMS_WEBHOOK_SECRET`.
6. Start interacting with `@NewsBot` in your Teams channel!

> [!TIP]
> **Free Tier Sleep & Wake-Up:**
> Because Render spins down after 15 minutes of inactivity on the free tier, waking it back up takes ~30 seconds. To wake it before posting a link, simply send `@NewsBot wake`.

---

## 💻 Local Development Setup

### Prerequisites
- Python 3.12+
- [uv](https://docs.astral.sh/uv/) package manager

### 1. Clone & Install Dependencies
```bash
git clone https://github.com/GauravBidani16/NURES_News_Builder.git
cd NURES_News_Builder
uv sync --all-extras --python 3.12
```

### 2. Configure Environment
```bash
cp .env.example .env
```
Edit `.env` with your API keys and credentials:
```env
LLM_API_KEY=your_gemini_api_key_here
WP_PUBLISH_ENABLED=false   # Keep false for safe local dry-run testing
```

### 3. Start Local Server
```bash
uv run uvicorn news_post_builder.web.app:app --host 127.0.0.1 --port 8000 --reload
```
Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

---

## 🧪 Testing & Code Quality

The project includes an exhaustive test suite of **87 unit and integration tests** with 100% offline mocked external calls.

* **Run all tests:**
  ```bash
  uv run pytest
  ```
* **Lint code (Ruff):**
  ```bash
  uv run ruff check .
  ```
* **Format code check (Ruff):**
  ```bash
  uv run ruff format --check .
  ```
* **Strict type checking (Mypy):**
  ```bash
  uv run mypy src
  ```

---

## 🔒 Security & Guardrails

* **Prompt Injection Protection:** The Gemini prompt treats all article text strictly as untrusted data, ignoring embedded prompt injection commands.
* **SSRF Defense:** The HTTP fetcher blocks loopback, link-local, private IP addresses (`127.0.0.1`, `10.0.0.0/8`, `192.168.0.0/16`), and non-HTTP protocols.
* **HMAC Signature Verification:** Incoming Microsoft Teams webhooks are verified using cryptographic HMAC-SHA256 tokens before any processing.
* **Idempotency Safeguard:** Stored SHA-256 publish keys prevent accidental duplicate post creation.
* **Secret Hygiene:** Comprehensive `.gitignore` protects `.env`, local SQLite databases (`./data/app.db`), and dry-run JSON dumps from ever entering version control.

---

## 📄 License

Internal use for Northwestern University Research / NURES News Builder. All rights reserved.
