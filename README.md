# 🎭 Quip-as-a-Service (Python)

<p align="center">
  <img src="assets/imgs/screenshot.png" width="800" alt="Quip-as-a-Service Banner" width="70%"/>
</p>


Ever needed a funny message for a loading screen or a placeholder?  
This tiny API returns random, creative, and hilarious quips.

Built for humans, humor, and loading screens.

---

## 🚀 API Usage

**Base URL**
```
http://localhost:3000/quip
```

**Method:** `GET`  
**Rate Limit:** `120 requests per minute per IP`

### 🔄 Example Request
```http
GET /quip
```

### ✅ Example Response
```json
{
  "quip": "Downloading more RAM"
}
```

Use it in apps, bots, landing pages, loading screens, or wherever you need a quick laugh.

---

## 🛠️ Self-Hosting

Want to run it yourself? It's lightweight and simple.

### 1. Clone this repository
```bash
git clone https://github.com/LavX/quip-as-a-service-py.git
cd quip-as-a-service-py
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Start the server
```bash
python main.py
```

The API will be live at:
```
http://localhost:3000/quip
```

You can also change the port using an environment variable:
```bash
PORT=5000 python main.py
```

---

## 🐳 Docker

### Using Pre-built Image from GHCR

The Docker image is automatically built and pushed to GitHub Container Registry on every push to main branch.

```bash
docker pull ghcr.io/lavx/quip-as-a-service-py:latest
docker run -p 3000:3000 -e PORT=3000 ghcr.io/lavx/quip-as-a-service-py:latest
```

### Building Locally

```bash
docker build -t quip-as-a-service-py .
docker run -p 3000:3000 -e PORT=3000 quip-as-a-service-py
```

### Docker Compose

Create a `docker-compose.yml`:

```yaml
version: '3.8'
services:
  qaas:
    image: ghcr.io/lavx/quip-as-a-service-py:latest
    ports:
      - "3000:3000"
    environment:
      - PORT=3000
    restart: unless-stopped
```

Then run:

```bash
docker-compose up -d
```

---

## 📁 Project Structure

```
quip-as-service-py/
├── main.py                      # FastAPI application
├── quips.json                   # Funny & humorous quips
├── requirements.txt             # Python dependencies
├── Dockerfile                   # Docker image definition
├── .devcontainer.json           # VS Code / Github devcontainer setup
├── .github/
│   └── workflows/
│       └── docker-release.yml    # GitHub Actions workflow for GHCR
└── README.md
```

---

## 📦 requirements.txt

```txt
fastapi==0.109.0
uvicorn[standard]==0.27.0
slowapi==0.1.9
```

---

## ⚓ Devcontainer

If you open this repo in Github Codespaces, it will automatically use `.devcontainer.json` to set up your environment. If you open it in VSCode, it will ask you if you want to reopen it in a container.

---

## 🛠️ Tech Stack

- **FastAPI** - Modern, fast web framework for building APIs
- **Uvicorn** - ASGI server for running FastAPI
- **Slowapi** - Rate limiting for FastAPI

---

## 👤 Inspiration

Inspired by the funny messages in Radarr, Sonarr, and Readarr.

---

## 🌐 About the Maintainer

This project is maintained by **LavX**. Explore more of my projects and services:

### 🚀 Services
- **[LavX Managed Systems](https://lavx.hu)** – Enterprise AI solutions, RAG systems, and LLMOps.
- **[LavX News](https://news.lavx.hu)** – Latest insights on AI, Open Source, and emerging tech.
- **[LMS Tools](https://tools.lavx.hu)** – 140+ free, privacy-focused online tools for developers and researchers.

### 🛠️ Open Source Projects
- **[AI Subtitle Translator](https://github.com/LavX/ai-subtitle-translator)** – LLM-powered subtitle translator using OpenRouter API.
- **[OpenSubtitles Scraper](https://github.com/LavX/opensubtitles-scraper)** – Web scraper for OpenSubtitles.org (no VIP required).
- **[Bazarr (LavX Fork)](https://github.com/LavX/bazarr)** – Automated subtitle management with OpenSubtitles.org scraper & AI translation.
- **[JFrog to Nexus OSS](https://github.com/LavX/jfrogtonexusoss)** – Automated migration tool for repository managers.
- **[WeatherFlow](https://github.com/LavX/weatherflow)** – Multi-platform weather data forwarding (WU to Windy/Idokep).
- **[Like4Like Suite](https://github.com/LavX/Like4Like-Suite)** – Social media automation and engagement toolkit.

---
## 📄 License

MIT, do whatever, just don't forget to tip your waitress.
