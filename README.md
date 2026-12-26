# Hey, I’m Paul 👋

I build **AI agents** and backend services, mostly in **Python** and **Java**.

I’m curious about what happens *after* the first answer. What if you change your mind, a tool times out, or someone needs to sign off?

## 🛠️ What I’m building

### 🧭 [Travel Navigator](https://github.com/Know4Fun/travel-navigator-aios)

*“Same trip, but can we make all the meals vegetarian?”*

The planner updates the dining options and reuses the hotel, transport, and sightseeing results that still fit. It streams progress as it goes and flags any constraints it can’t satisfy after five rounds.

`Python` `FastAPI` `AIOS` · [Cache reuse test](https://github.com/Know4Fun/travel-navigator-aios/blob/main/tests/test_blackboard.py#L44-L80) · [Streaming test](https://github.com/Know4Fun/travel-navigator-aios/blob/main/tests/test_api.py#L38-L50)

### 🛒 [Smart Shopping Copilot](https://github.com/Know4Fun/smart-shopping-copilot)

*“Can you compare the second and third laptops?”*

The Python agent gets product IDs and rankings from a Java catalog over MCP. That way, “the second one” means the second card on your screen.

`Python` `Java` `MCP` · [Tests for timeouts, cancellation, and tool limits](https://github.com/Know4Fun/smart-shopping-copilot/blob/174cadcfaab4b5aa1a9f367b87f28d442534c7f2/agent/tests/test_agent_api.py#L544-L729)

### 📝 [Meeting Agent for Feishu](https://github.com/Know4Fun/dsh-super-agent-meeting/blob/main/README.en.md)

*“We agreed on a next step. Did it get done?”*

This prototype turns meeting transcripts into notes. The organizer can pick an action item, attach evidence of completion, and follow the review on a single Feishu card.

`TypeScript` `DeepSeek Harness`

## 📚 What I’m researching

When a student gets a math problem wrong, can an AI tutor spot the step where their reasoning went off track and pick a useful exercise to try next?
