<div align="center">
  <a href="https://forexnewsradar.com">
    <img src="https://raw.githubusercontent.com/ForexNewsRadar/forexnewsradar-mcp/main/docs/assets/banner-hero.png" alt="ForexNewsRadar: 18-Pair FX & Gold Macro Radar and Prop-Firm VETO Shield" width="100%" />
  </a>

  <br />
  <br />

  <h1>ForexNewsRadar</h1>

  <p>
    <strong>Institutional 18-Pair FX &amp; Metals Macro Surprise Radar, T-5m Prop-Firm VETO Shield,<br />
    Zero-DLL MetaTrader 5 SDK &amp; Official Remote MCP Server</strong>
  </p>

  <p>
    <a href="https://forexnewsradar.com"><img src="https://img.shields.io/badge/Terminal-forexnewsradar.com-0F172A?style=flat-square&logo=cloudflare&logoColor=F59E0B" alt="Live Terminal" /></a>
    <a href="https://registry.modelcontextprotocol.io/?q=com.forexnewsradar"><img src="https://img.shields.io/badge/MCP_Registry-com.forexnewsradar%2Fmcp-111827?style=flat-square&logo=modelcontextprotocol&logoColor=10B981" alt="Official MCP Registry" /></a>
    <a href="https://forexnewsradar.com/?mcp=1"><img src="https://img.shields.io/badge/MCP-2026--07--28_HTTP-111827?style=flat-square&logoColor=38BDF8" alt="MCP 2026-07-28" /></a>
    <a href="https://forexnewsradar.com/guides"><img src="https://img.shields.io/badge/Academy-Video_Guides-111827?style=flat-square&logo=youtube&logoColor=EF4444" alt="Video Academy" /></a>
  </p>

  <p>
    <a href="https://forexnewsradar.com">Web Terminal</a> &nbsp;&bull;&nbsp;
    <a href="https://forexnewsradar.com/?mcp=1">Remote MCP</a> &nbsp;&bull;&nbsp;
    <a href="https://github.com/ForexNewsRadar/forexnewsradar-mcp">MT5 PropShield SDK</a> &nbsp;&bull;&nbsp;
    <a href="https://forexnewsradar.com/solutions">Playbooks</a> &nbsp;&bull;&nbsp;
    <a href="https://forexnewsradar.com/openapi.json">OpenAPI 3.1</a> &nbsp;&bull;&nbsp;
    <a href="https://forexnewsradar.com/llms.txt">llms.txt</a>
  </p>
</div>

---

### Dual-UX Architecture: Human Desk + MT5 Bots + AI Agents

ForexNewsRadar delivers deterministic macro-news risk telemetry on Cloudflare Edge across **Tokyo, London, and New York** sessions (`18` FX majors, JPY crosses, Gold `XAUUSD`, and Silver `XAGUSD`). Every surface reads the exact same live engine: **EUR/USD is live and free permanently**, while one stateless Bearer token (`FNR_API_KEY`) unlocks all 18 pairs across Web, MT5, REST API, and Remote MCP.

<p align="center">
  <a href="https://forexnewsradar.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ForexNewsRadar/forexnewsradar-mcp/main/docs/assets/terminal-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ForexNewsRadar/forexnewsradar-mcp/main/docs/assets/terminal-light.png" />
      <img src="https://raw.githubusercontent.com/ForexNewsRadar/forexnewsradar-mcp/main/docs/assets/terminal-dark.png" alt="ForexNewsRadar Dual-Theme Terminal & 4-Guard Prop-Firm Shield" width="100%" />
    </picture>
  </a>
</p>

---

### Core Platform & Open-Source SDK

| Surface | Entry Point | Purpose |
| :--- | :--- | :--- |
| **Web Terminal** | [`forexnewsradar.com`](https://forexnewsradar.com) | Dark & Daylight Desk, `T-5m` timers, `σ` scoring & closed ECN log |
| **Remote MCP** | [`/?mcp=1`](https://forexnewsradar.com/?mcp=1) · [`Registry`](https://registry.modelcontextprotocol.io/?q=com.forexnewsradar) | Streamable HTTP (`POST /mcp`) for Claude Code, Cursor, Codex, Grok & MT5 |
| **MT5 SDK** | [`forexnewsradar-mcp`](https://github.com/ForexNewsRadar/forexnewsradar-mcp) | Zero-DLL `PropShield.mq5`, `ForexNewsRadar.mqh`, RAM bus & `.ex5` guard |
| **REST & Specs** | [`/openapi.json`](https://forexnewsradar.com/openapi.json) · [`/llms.txt`](https://forexnewsradar.com/llms.txt) | 250B `?compact=1` JSON for `WebRequest()`, Python & agents (`EURUSD` free) |
| **Playbooks** | [`/solutions`](https://forexnewsradar.com/solutions) | Guides for [Prop News Rules](https://forexnewsradar.com/solutions/prop-firm-news-rule-mt5-ea), [Calendar Fix](https://forexnewsradar.com/solutions/mqlcalendarvalue-disabled-prop-firm-fix), [`.ex5` Sweeps](https://forexnewsradar.com/solutions/delete-pending-orders-before-news-mt5) & [MCP](https://forexnewsradar.com/solutions/forex-gold-macro-news-mcp-server) |
| **Video Academy** | [`/guides`](https://forexnewsradar.com/guides) · [`YouTube`](https://www.youtube.com/@ForexNewsRadar) | 1080p technical walkthroughs on VETO shields, MT5 & MCP setup |

---

### Monitored 18-Pair Matrix (3 Global Sessions)

| Asset Class | Live Instrument Pages |
| :--- | :--- |
| **Metals** | [`XAU/USD`](https://forexnewsradar.com/pairs/xauusd) · [`XAG/USD`](https://forexnewsradar.com/pairs/xagusd) |
| **G10 Majors** | [`EUR/USD` (Free)](https://forexnewsradar.com/pairs/eurusd) · [`GBP/USD`](https://forexnewsradar.com/pairs/gbpusd) · [`USD/JPY`](https://forexnewsradar.com/pairs/usdjpy) · [`AUD/USD`](https://forexnewsradar.com/pairs/audusd) · [`USD/CAD`](https://forexnewsradar.com/pairs/usdcad) · [`USD/CHF`](https://forexnewsradar.com/pairs/usdchf) · [`NZD/USD`](https://forexnewsradar.com/pairs/nzdusd) |
| **JPY & Crosses** | [`EUR/JPY`](https://forexnewsradar.com/pairs/eurjpy) · [`GBP/JPY`](https://forexnewsradar.com/pairs/gbpjpy) · [`CAD/JPY`](https://forexnewsradar.com/pairs/cadjpy) · [`AUD/JPY`](https://forexnewsradar.com/pairs/audjpy) · [`NZD/JPY`](https://forexnewsradar.com/pairs/nzdjpy) · [`CHF/JPY`](https://forexnewsradar.com/pairs/chfjpy) · [`EUR/AUD`](https://forexnewsradar.com/pairs/euraud) · [`GBP/AUD`](https://forexnewsradar.com/pairs/gbpaud) · [`EUR/CHF`](https://forexnewsradar.com/pairs/eurchf) |

---

### Connect & Follow

<p align="left">
  <a href="https://forexnewsradar.com"><img src="https://img.shields.io/badge/Website-forexnewsradar.com-111827?style=flat-square&logo=googlechrome&logoColor=F59E0B" alt="Website" /></a>
  <a href="https://x.com/ForexNewsRadarX"><img src="https://img.shields.io/badge/Follow-@ForexNewsRadarX-111827?style=flat-square&logo=x&logoColor=FFFFFF" alt="X" /></a>
  <a href="https://www.youtube.com/@ForexNewsRadar"><img src="https://img.shields.io/badge/YouTube-@ForexNewsRadar-111827?style=flat-square&logo=youtube&logoColor=EF4444" alt="YouTube" /></a>
  <a href="https://dev.to/forexnewsradar"><img src="https://img.shields.io/badge/DEV.to-@forexnewsradar-111827?style=flat-square&logo=devdotto&logoColor=FFFFFF" alt="Dev.to" /></a>
  <a href="https://reddit.com/r/ForexNewsRadar"><img src="https://img.shields.io/badge/Reddit-r%2FForexNewsRadar-111827?style=flat-square&logo=reddit&logoColor=FF4500" alt="Reddit" /></a>
  <a href="https://www.mql5.com/en/users/forexnewsradar"><img src="https://img.shields.io/badge/MQL5-forexnewsradar-111827?style=flat-square&logoColor=38BDF8" alt="MQL5" /></a>
  <a href="https://forexnewsradar.com/partners"><img src="https://img.shields.io/badge/Partners-35%25--50%25_Portal-111827?style=flat-square&logoColor=10B981" alt="Partner Program" /></a>
</p>
