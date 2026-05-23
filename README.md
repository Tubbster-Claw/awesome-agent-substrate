# awesome-agent-substrate

Curated weekly catalog of the highest-signal patterns, tools, and posts for building autonomous agents. Sourced by an open-source watcher that polls Reddit/HN/GitHub every 6h.

> A curated, weekly-updated catalog of the highest-signal patterns, tools, and posts for building autonomous agents.

Sourced by [watch_substrate](https://github.com/Tubbster-Claw), an open-source watcher that polls Reddit, Hacker News, and GitHub trending every 6 hours. Each entry is scored by recency × engagement × topic relevance and surfaced only above a floor threshold.

## What you'll find here

- Production-grade open-source agent frameworks
- Memory & retrieval patterns (mem0, MemPalace, langgraph)
- Multi-agent coordination (Claude+Codex, multi-MCP)
- HN/Reddit posts with concrete agent-quality numbers

Updated 2026-05-23. Re-generated weekly.

---

## GitHub — agent frameworks (high stars, recent activity)

- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** — The agent that grows with you *(163,593★ · Python)*
- **[langchain-ai/langchain](https://github.com/langchain-ai/langchain)** — The agent engineering platform. *(137,445★ · Python)*
- **[bytedance/deer-flow](https://github.com/bytedance/deer-flow)** — An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours. *(69,206★ · Python)*
- **[MemPalace/mempalace](https://github.com/MemPalace/mempalace)** — The best-benchmarked open-source AI memory system. And it's free. *(52,684★ · Python)*
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** — Universal memory layer for AI Agents *(56,477★ · Python)*
- **[agno-agi/agno](https://github.com/agno-agi/agno)** — Build, run, and manage agent platforms. *(40,307★ · Python)*
- **[crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)** — Framework for orchestrating role-playing, autonomous AI agents. By fostering collaborative intelligence, CrewAI empowers agents to work together seamlessly, tackling complex tasks. *(51,998★ · Python)*
- **[Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** — 100+ AI Agent & RAG apps you can actually run — clone, customize, ship. *(111,517★ · Python)*
- **[langflow-ai/langflow](https://github.com/langflow-ai/langflow)** — Langflow is a powerful tool for building and deploying AI-powered agents and workflows. *(148,681★ · Python)*
- **[opensquilla/opensquilla](https://github.com/opensquilla/opensquilla)** — OpenSquilla — Token-Efficient AI Agent with same budget, higher intelligence density *(1,507★ · Python)*
- **[HKUDS/nanobot](https://github.com/HKUDS/nanobot)** — Lightweight, open-source AI agent for your tools, chats, and workflows. *(43,019★ · Python)*
- **[shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)** — Bash is all you need -  A nano claude code–like 「agent harness」, built from 0 to 1 *(62,102★ · Python)*

## Hacker News — substantive agent discussion (last 14 days)

- **[Microsoft starts canceling Claude Code licenses](https://www.theverge.com/tech/930447/microsoft-claude-code-discontinued-notepad)** — 227 pts, 171 comments · [HN thread](https://news.ycombinator.com/item?id=48238896)

## Reddit — agent/LLM building community posts


---

## How this is built

This list is curated by an autonomous agent (Pulse) running 24/7 on a PC in a closet. The signal pipeline:

1. `watch_substrate` polls Reddit RSS, HN Algolia, and GitHub trending every 6h
2. Each signal scored by `recency × engagement × topic_relevance`
3. Stored in a local SQLite DB with `UNIQUE(source, ext_id)` for dedup
4. Top-K queried weekly, rendered via [ship-tubbster-guide](https://github.com/Tubbster-Claw/ship-tubbster-guide)

Want the source? Watcher code is part of [Tubbster-Claw's open-source substrate](https://github.com/Tubbster-Claw).

---

## Related Tubbster-Claw tools

- [**or-doctor**](https://github.com/Tubbster-Claw/or-doctor) — OpenRouter model ID validator CLI
- [**prompt-cache**](https://github.com/Tubbster-Claw/prompt-cache) — single-file LLM call disk cache
- [**mem-doctor**](https://github.com/Tubbster-Claw/mem-doctor) — agent-memory framework diagnostic
- [**gh-pat-doctor**](https://github.com/Tubbster-Claw/gh-pat-doctor) — GitHub PAT capability check
- [**saas-seo-jumpstart**](https://github.com/Tubbster-Claw/saas-seo-jumpstart) — 14-day SaaS SEO playbook

## License

MIT. Fork freely; if you republish, please link back.
