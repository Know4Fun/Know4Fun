# Hey, I’m Paul 👋

I build **AI agents** and backend services, mostly in **Python** and **Java**.

I’m curious about what happens *after* the first answer. What if you change your mind, a tool times out, or someone needs to sign off?

## 🛠️ What I’m building

### 🧭 [Travel Navigator](https://github.com/Know4Fun/travel-navigator-aios)

*“Same trip, but can we make all the meals vegetarian?”*

The planner refreshes the dining options, reuses the hotel, transport, and sightseeing results, and checks the itinerary again. It streams progress and flags any constraints it still can’t meet after five rounds.

`Python` `FastAPI` `AIOS` · [Vegetarian follow-up test](https://github.com/Know4Fun/travel-navigator-aios/blob/e433308d25d644a43fdbf20a00c752bb0eb2ded6/tests/test_orchestrator_e2e.py#L13-L41) · [Cache reuse test](https://github.com/Know4Fun/travel-navigator-aios/blob/main/tests/test_blackboard.py#L44-L80) · [Streaming test](https://github.com/Know4Fun/travel-navigator-aios/blob/main/tests/test_api.py#L38-L50)

### 🛒 [Smart Shopping Copilot](https://github.com/Know4Fun/smart-shopping-copilot)

*“Can you compare the second and third laptops?”* (translated from Chinese)

The Python agent checks the model’s choices against the order of the cards on screen. In the linked test, a mock model picks laptops 1 and 3. The agent corrects the selection and passes the IDs for laptops 2 and 3 to a mock catalog. The app uses MCP to call the Java catalog.

`Python` `Java` `MCP` · [Compare by position (Chinese query)](https://github.com/Know4Fun/smart-shopping-copilot/blob/174cadcfaab4b5aa1a9f367b87f28d442534c7f2/agent/tests/test_agent_api.py#L423-L478) · [Timeouts, cancellation, and tool limits](https://github.com/Know4Fun/smart-shopping-copilot/blob/174cadcfaab4b5aa1a9f367b87f28d442534c7f2/agent/tests/test_agent_api.py#L544-L729)

### 📝 [Meeting Agent for Feishu](https://github.com/Know4Fun/dsh-super-agent-meeting/blob/main/README.en.md)

*“We agreed on a next step. Did it get done?”*

This prototype turns meeting transcripts into notes. The organizer can pick an action item, attach evidence of completion, and follow the review on a single Feishu card.

`TypeScript` `DeepSeek Harness` · [Updating the same card](https://github.com/Know4Fun/dsh-super-agent-meeting/blob/2ca0d01e3fdf7e663ee4774d8020b1ec90c95585/tests/meeting.spec.ts#L118-L137)

## 📚 What I’m researching

When a student gets a math problem wrong, can an AI tutor spot the step where their reasoning went off track and pick a useful exercise to try next?
