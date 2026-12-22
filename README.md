<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@5419ae1efe36924d2ce3a84ca9012dc6ff45d531/assets/OneClick.mp4"><img src="./assets/OneClick.webp" width="100%" alt="Sanjeev Karthick · Backend Engineer and Applied AI. Watch my 85-second story about cutting checkout time by 30% on Samsung’s US online store."></a>
</p>

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@5419ae1efe36924d2ce3a84ca9012dc6ff45d531/assets/OneClick.mp4"><strong>▶ Play the film</strong></a> &nbsp; · &nbsp; <a href="#inside-checkout">Engineering</a> &nbsp; · &nbsp; <a href="#applied-ai">Projects</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/sanjeev-karthick/">LinkedIn ↗</a>
</p>

I’m **Sanjeev Karthick**. I spent 3+ years at Samsung working on the cart, checkout and product catalog for [www.samsung.com/us](https://www.samsung.com/us/). I also build tools that help people search files and check product information.

## Inside checkout

**Why ask Maya for her address twice?** On Friday, she buys a Galaxy Z Fold8 Ultra and chooses to save her address and payment method. On Monday, she comes back for a case. She can review both details, change either one or place the order in one click.

I led the design and implementation of one-click checkout for returning shoppers. **Checkout time fell 30%.**

<sub>The film is my illustrated reconstruction with a fictional shopper, example data and synthetic narration. <a href="https://github.com/Sanjeev-Karthick/Sanjeev-Karthick/raw/refs/heads/main/assets/OneClick.mp4">Download MP4</a></sub>

### What happens behind the click

| Jump to scene | What I changed | Result |
| :--- | :--- | :--- |
| [00:34 · Cart](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@5419ae1efe36924d2ce3a84ca9012dc6ff45d531/assets/OneClick.mp4#t=34) | I prepared order IDs ahead of time. If another cart held a lock on one row, the next request could skip it and claim a different ID. | **80 ms** off cart creation |
| [00:49 · Orders](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@5419ae1efe36924d2ce3a84ca9012dc6ff45d531/assets/OneClick.mp4#t=49) | I ran independent service calls and fraud checks in parallel, then waited for both results before proceeding. | **7% higher throughput** at 7,000 requests/min |
| [01:01 · Alerts](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@5419ae1efe36924d2ce3a84ca9012dc6ff45d531/assets/OneClick.mp4#t=61) | I moved back-in-stock alerts to a background queue and reused cached product data across jobs. | **3× faster** processing |
| [01:09 · Listings](https://cdn.jsdelivr.net/gh/Sanjeev-Karthick/Sanjeev-Karthick@5419ae1efe36924d2ce3a84ca9012dc6ff45d531/assets/OneClick.mp4#t=69) | I used Playwright to read partner listings, including Best Buy, and a language model to flag discrepancies for review. | **10 hours saved** per week |

## Applied AI

### [Agent Bucket ↗](https://github.com/Sanjeev-Karthick/agent-bucket)

*Which file in this S3 bucket explains how to rotate access keys?*

I built a search service that indexes passages in LanceDB and returns the source URI with each match. Agents can call the read-only `search_objects` tool through MCP. People can use the web console or REST API.

[Run the offline demo](https://github.com/Sanjeev-Karthick/agent-bucket#quickstart-offline-demo) · [Architecture](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/architecture.md) · [Why a single node?](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/adr/0001-single-node-first.md)

### [Equity Research Assistant ↗](https://github.com/Sanjeev-Karthick/equity-research-assistant)

*How did Apple’s share price move last week, and what news came out?*

I used Amazon Bedrock to coordinate agents that retrieve prices through Lambda, search for news and combine the findings into a brief with sources. A session ID keeps follow-up questions in context.

[System diagram](https://github.com/Sanjeev-Karthick/equity-research-assistant#architecture) · [API examples](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/API.md) · [Agent roles](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/FEATURES.md)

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
