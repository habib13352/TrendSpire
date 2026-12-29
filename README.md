<!-- TRENDING_START -->
# 📈 GitHub Trending - Daily

_Last updated: 2026-12-29 05:17 UTC_

| Repository | ⭐ Stars | Language | Description |
|------------|--------:|----------|-------------|

| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | 11294 | Python | Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser. |

| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | 22906 | Python | 📡 Your personal AI news radar. Less noise, more signal. | 用 AI 构建你专属的新闻雷达 |

| [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | 4079 | Rust | Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端 |

| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 28647 | Python | Autonomous Hacking Agent for Red Team |

| [NVIDIA/warp](https://github.com/NVIDIA/warp) | 8798 | Python | A Python framework for GPU-accelerated simulation, robotics, and machine learning. |

| [lusor-ai/lusor](https://github.com/lusor-ai/lusor) | 2769 | TypeScript | Bring agents to mobile. Deploy real iPhones and Android devices in the cloud at scale. |

| [google/or-tools](https://github.com/google/or-tools) | 16657 | C++ | Google's Operations Research tools: |

| [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser) | 1823 | Python | Open-source anti-detect fingerprint browser built on patched Chromium — isolated profiles, proxies & local runtime for AI agents (Claude, GPT/Codex, Antigravity & MCP). |

| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 128996 | Python | Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees. |

| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | 88556 | Python | Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows. |
<!-- TRENDING_END -->

# TrendSpire

TrendSpire gathers trending repositories from GitHub and stores them in `TRENDING.md`. GitHub Actions keep the digest fresh and leverage OpenAI Codex to continuously improve the codebase.

## Features

- Automated scraping of GitHub's trending page with configurable language, time range and result limit.
- Daily workflow to regenerate `TRENDING.md` and update this README.
- Scheduled Codex runs that suggest small refactors and new tests via pull requests.
- Token and cost tracking for all Codex requests.
- Persistent memory stored under `trendspire_memory/` enables the AI to
  iteratively refine its suggestions across runs and open automated pull
  requests with context.

## What TrendSpire Does Today

- `python -m src.fetch_trending` — scrape GitHub Trending
- `python -m src.render_digest` — render TRENDING.md & inject into README.md

### AI Agents (coming soon)
See [AGENTS.md](./AGENTS.md) and [ai_loop/README.md](./ai_loop/README.md) for details on the self-improvement loop.

## Getting Started

1. **Install dependencies**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Run the setup wizard**
   ```bash
   python scripts/setup_wizard.py
   ```
   This interactive script stores your preferred trending options and OpenAI API key.
   You can rerun it at any time to change the configuration.

3. **Run the trending scraper**
   ```bash
   python -m src.render_digest
   ```
   The latest results will appear in `TRENDING.md` and the README.


## GitHub Actions

### Update Digest

The workflow [`update_digest.yml`](.github/workflows/update_digest.yml) runs every day at 08:00 UTC. It installs the dependencies, executes `python -m src.render_digest`, and commits any changes to `TRENDING.md` and `README.md`.

### Codex Automation

Another workflow [`ai_loop.yml`](.github/workflows/ai_loop.yml) drives the Codex automation using [`ai_loop/autoloop.py`](ai_loop/autoloop.py). It supports two modes:

- **Daily** – diff-based improvements using `gpt-3.5-turbo`.
- **Weekly** – a full repository review with `gpt-4o`.

Each run applies the returned diff, executes the test suite and, when successful, creates a branch and pull request. Summaries, cost logs and the raw diff are saved under `codex_logs/` and uploaded as workflow artifacts. The workflow also caches the `trendspire_memory/` directory so the AI can refine its suggestions over time.

To run the Codex automation locally you can execute:

```bash
python -m ai_loop.autoloop
```

### API usage reports

The file `logs/api_usage.*` records token counts and cost. Set `API_LOG_FORMAT`
to `csv`, `json` or `txt` to control the format. Run `python
scripts/summarize_usage.py` for a quick summary grouped by model.

### Running tests

After installing the requirements you can run the entire test suite with

```bash
pytest
```

Additional tips for contributors are available in
[docs/DEVELOPER.md](docs/DEVELOPER.md).
---

### 🗃 Archived & Legacy Code

This repo includes experimental or deprecated files that are not part of the active AI loop. These are stored in:

- `legacy/` – old logic and patch tools
- `archive/` – past metrics and planning reports
- `later/` – utilities planned for future releases (Phase 5+)
