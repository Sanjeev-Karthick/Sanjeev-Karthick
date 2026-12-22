<p>
<picture>
  <source media="(max-width: 680px)" srcset="./assets/profile-compact.svg">
  <img width="100%" src="./portfolio.svg" alt="Sanjeev Karthick, Software Engineer in backend systems and applied AI. 3+ years at Samsung. 30% less checkout time, 80 ms faster cart creation, 3× faster stock notification processing.">
</picture>
</p>

<p align="center">
  <a href="#projects"><strong>Projects</strong></a> &nbsp;·&nbsp;
  <a href="#engineering"><strong>Impact</strong></a> &nbsp;·&nbsp;
  <a href="#stack"><strong>Stack</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sanjeev-karthick/"><strong>LinkedIn</strong></a>
</p>

I’ve worked on cart and checkout for [Samsung’s US online store](https://www.samsung.com/us/), where cart traffic peaked at **15,000 requests per minute**. I also build AI tools that show where their answers come from.

## Projects

<p align="center">
  <a href="https://github.com/Sanjeev-Karthick/agent-bucket"><img width="414" src="./assets/agent-bucket.svg" alt="Agent Bucket · Search S3 files with REST or MCP and trace matches to their source. FastAPI and LanceDB. Open repository."></a>
  <a href="https://github.com/Sanjeev-Karthick/equity-research-assistant"><img width="414" src="./assets/equity-research.svg" alt="Equity Research Assistant · Combine filings, market data and news into a research brief. Amazon Bedrock, Lambda and OpenSearch. Open repository."></a>
</p>

<details>
<summary><strong>Agent Bucket</strong> · How does a search work?</summary>

An operator syncs a bucket prefix. The service reads the files, splits them into passages and indexes them locally in LanceDB. The original files stay in S3.

An agent can then call the read-only MCP tool `search_objects`.

```json
{
  "request": {
    "query": "rotate access keys",
    "mode": "keyword",
    "limit": 3
  }
}
```

Each match includes the source URI, the passage and its score. The same search works through REST and the web console.

[Run the offline demo](https://github.com/Sanjeev-Karthick/agent-bucket#quickstart-offline-demo) · [Architecture](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/architecture.md) · [Why a single node?](https://github.com/Sanjeev-Karthick/agent-bucket/blob/main/docs/adr/0001-single-node-first.md)

</details>

<details>
<summary><strong>Equity Research Assistant</strong> · How do the agents split the work?</summary>

*“How did Apple’s share price move last week, and what news came out?”*

A Bedrock supervisor routes this question to specialist agents.

- The **market data agent** requests price history through Lambda.
- The **news agent** searches the knowledge base and can look up recent coverage.
- The **summarizer** combines the findings into a brief with sources.

The `POST /research` response includes a `session_id` for follow-up questions.

[System diagram](https://github.com/Sanjeev-Karthick/equity-research-assistant#architecture) · [API examples](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/API.md) · [Agent roles](https://github.com/Sanjeev-Karthick/equity-research-assistant/blob/main/docs/FEATURES.md)

</details>

## Engineering

<p>
<a href="https://www.linkedin.com/posts/activity-7387182033858600960-xOYV">
  <picture>
    <source media="(max-width: 680px)" srcset="./assets/checkout-pilot-compact.svg">
    <img width="100%" src="./assets/checkout-pilot.svg" alt="AI Checkout Pilot · 2nd place among 50+ teams at the Samsung US E-Commerce AI Hackathon 2025. See the LinkedIn post.">
  </picture>
</a>
</p>

My team and I used RAG and MCP to guide shoppers through checkout and automatically resolve minor cart issues.

### Inside Samsung’s US online store

<details>
<summary><strong>80 ms faster cart creation</strong> · Reducing database contention</summary>

At peak traffic, requests competed for order IDs. I precomputed IDs and used non-blocking row locks so concurrent requests could claim different IDs without waiting on the same row. That cut cart creation latency by **15%**.

</details>

<details>
<summary><strong>7% higher order throughput</strong> · Running independent checks in parallel</summary>

I separated the service calls and fraud checks that could run independently, then waited for all required results before continuing. At **7,000 requests per minute**, the Place Order API delivered **7% higher throughput**.

![Simplified example of the Place Order flow. A service call and fraud check run concurrently and join before the request continues.](./assets/parallel-calls.svg)

</details>

<details>
<summary><strong>30% less checkout time</strong> · Simplifying repeat purchases</summary>

I led the design and implementation of one-click checkout. Returning customers could complete a repeat purchase in fewer steps, cutting checkout time by **30%**.

</details>

<details>
<summary><strong>3× faster processing</strong> · Back-in-stock notifications</summary>

Notification jobs repeatedly fetched the same data when products came back in stock. I moved the work to an asynchronous queue and cached frequent lookups.

</details>

<details>
<summary><strong>10 hours saved each week</strong> · Automating product checks</summary>

I used Playwright to collect product content from partner retailers, including Best Buy, and an LLM to automate checks the operations team performed by hand.

</details>

## Stack

**Backend** &nbsp; `TypeScript` `Node.js` `Java` `Spring Boot` `Python`  
**Data & messaging** &nbsp; `PostgreSQL` `CockroachDB` `Redis` `RabbitMQ`  
**Applied AI** &nbsp; `Amazon Bedrock` `OpenSearch` `RAG` `MCP`  
**Infrastructure & tools** &nbsp; `AWS` `Docker` `New Relic` `Grafana` `Playwright`

---

<p align="center">
  <strong>College of Engineering, Guindy · Anna University</strong><br>
  <sub>B.E. in Computer Science and Engineering</sub>
</p>

<p align="center">
  <a href="https://github.com/Sanjeev-Karthick?tab=repositories&amp;type=public">All public repositories ↗</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sanjeev-karthick/">Connect on LinkedIn ↗</a>
</p>
