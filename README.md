# Omnigate.ai

**Privacy-first, self-hosted LLM API gateway and local proxy for AI agents and code editors.**  
Track token usage in real time, audit API requests locally, and never let your API keys leave your machine.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Node.js](https://img.shields.io/badge/Node.js-ESM-green.svg)
![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)

---

## ✨ Why Omnigate.ai?

- **Local Key Isolation**: Keep provider API keys on your own machine instead of pasting them into third-party dashboards.
- **Real-Time Token & Cost Tracking**: Monitor prompt/completion tokens across editors and autonomous agents.
- **Request Auditing**: Inspect every LLM request and response passing through the local proxy.
- **CLI & Docker Ready**: Run via the `omnigate` CLI (`./bin/omnigate.js`), Node.js (`server.js`), or Docker.

---

## 📦 Quick Start

### Using npm / CLI
```bash
npm install -g .
omnigate
```

### Running from Source
```bash
npm install
npm start
```

### Running with Docker
```bash
docker build -t omnigate-ai .
docker run -p 3000:3000 omnigate-ai
```

---

## 📁 Project Structure
- `bin/omnigate.js` — CLI entrypoint (`omnigate` binary)
- `server.js` — Core local proxy and API gateway server
- `Dockerfile` — Containerized deployment

## 📄 License
MIT License — see [`LICENSE`](LICENSE).
