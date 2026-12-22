<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4" title="Play Behind One Click · 1 minute 28 seconds">
    <picture>
      <source media="(max-width: 680px)" srcset="./assets/behind-one-click-mobile.webp">
      <img src="./assets/behind-one-click.webp" width="100%" alt="Sanjeev Karthick, backend engineer and applied AI developer. Watch how I cut checkout time by 30% on www.samsung.com/us. Play the 88-second film.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4"><strong>▶ Watch Behind One Click</strong></a> &nbsp; · &nbsp;
  <a href="#engineering">Engineering</a> &nbsp; · &nbsp;
  <a href="#applied-ai">Projects</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/sanjeev-karthick/">LinkedIn ↗</a>
</p>

I’m **Sanjeev Karthick**. I spent 3+ years building cart, checkout and product catalog services for [Samsung’s US online store](https://www.samsung.com/us/). I led the design and implementation of **one-click checkout**, cutting checkout time by **30%** for returning shoppers.

### Why should Maya type her address twice?

[On Friday](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=8), Maya buys a Galaxy Z Fold8 Ultra. She chooses to save her address and payment method. [On Monday](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=20), she comes back for a case. The flow I built lets her review both details, edit either one or place the order in one click.

<sub>My animated reconstruction uses a fictional shopper, sample screens and synthetic narration. &nbsp; <a href="./assets/Transcript.md">Read the transcript</a> &nbsp; · &nbsp; <a href="https://github.com/Sanjeev-Karthick/Sanjeev-Karthick/raw/c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4">Download MP4</a></sub>

## Engineering

| Film chapter | What I changed | Result |
| :--- | :--- | :--- |
| [00:34 · Cart](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=34) | I generated order IDs in advance. When one cart locked a database row, the next cart could skip it and claim a free ID. | **80 ms** faster cart creation |
| [00:50 · Orders](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=50) | I ran independent service calls and fraud checks in parallel, then joined the results before the order could proceed. | **7% higher throughput** at 7,000 requests/min |
| [01:03 · Alerts](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=63) | I moved back-in-stock alerts to a background queue. Workers reused cached product data across notifications. | **3× faster** processing |
| [01:11 · Listings](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@c7d8fc6fc7ef6fe0276b9599863877a90c98ba4f/assets/Behind-One-Click.mp4#t=71) | I used Playwright to read product pages at partner retailers, including Best Buy, and a language model to flag mismatches for review. | **10 hours saved** each week |

## Applied AI

<p align="center">
  <a href="https://github.com/Sanjeev-Karthick/agent-bucket"><img src="./assets/bucket-preview.webp" width="375" alt="Open Agent Bucket. Search S3 files through REST or MCP and trace matches to the source."></a>
  <a href="https://github.com/Sanjeev-Karthick/equity-research-assistant"><img src="./assets/equity-preview.webp" width="375" alt="Open Equity Research Assistant. Combine market data, filings and news into a research brief with sources."></a>
</p>

<details>
<summary><strong>Agent Bucket</strong> · Which file explains how to rotate access keys?</summary>

I built a search service for S3-compatible storage. It indexes passages in LanceDB and returns the source URI with each match. Agents can call the read-only `search_objects` tool through MCP. People can search from a web console or the REST API.

[Run the offline demo](https://github.com/Sanjeev-Karthick/agent-bucket#quickstart-offline-demo) · [Architecture](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/architecture.md) · [Why a single node?](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/adr/0001-single-node-first.md)

</details>

<details>
<summary><strong>Equity Research Assistant</strong> · How did Apple’s share price move last week, and what news came out?</summary>

I used Amazon Bedrock to coordinate agents that retrieve prices through Lambda, search news and filings, and combine the findings into a brief with sources. A session ID keeps follow-up questions in context.

[System diagram](https://github.com/Sanjeev-Karthick/equity-research-assistant#architecture) · [API examples](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/API.md) · [Agent roles](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/FEATURES.md)

</details>

> **[AI Checkout Pilot ↗](https://www.linkedin.com/posts/activity-7387182033858600960-xOYV) · 2nd place among 50+ teams**  
> At Samsung’s 2025 US E-Commerce AI Hackathon, my team used RAG and MCP to guide shoppers through checkout and resolve minor cart issues automatically.

## Tools I work with

**Services** &nbsp; TypeScript, Node.js, Java, Spring Boot, Python  
**Storage and messaging** &nbsp; PostgreSQL, CockroachDB, Redis, RabbitMQ  
**AI and infrastructure** &nbsp; Amazon Bedrock, OpenSearch, MCP, AWS, Docker, Playwright  
**Observability** &nbsp; New Relic, Grafana

---

**Sanjeev Karthick** · B.E. Computer Science and Engineering, College of Engineering, Guindy, Anna University

[Connect on LinkedIn](https://www.linkedin.com/in/sanjeev-karthick/) · [Explore my repositories](https://github.com/Sanjeev-Karthick?tab=repositories&type=public)

