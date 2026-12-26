# Hi, I'm Know4Fun

I build AI agents and the backend services they rely on, mostly in Python and Java. I’m especially interested in what happens when a tool times out, a user changes their mind, or a task needs human review.

## Selected projects

### [Travel Navigator](https://github.com/Know4Fun/travel-navigator-aios) · Python, FastAPI, AIOS

If you change your meal preferences, why should a trip planner look up your hotel again? Travel Navigator splits a trip into four parts and reuses the results that are still valid. It streams planning progress to the client and flags unresolved constraints when the agents reach their negotiation limit.

[See the cache invalidation test](https://github.com/Know4Fun/travel-navigator-aios/blob/main/tests/test_blackboard.py#L44-L80) · [Explore the streaming API test](https://github.com/Know4Fun/travel-navigator-aios/blob/main/tests/test_api.py#L38-L50)

### [Smart Shopping Copilot](https://github.com/Know4Fun/smart-shopping-copilot) · Python, Java, MCP

A Python agent queries a Java catalog service over MCP to compare consumer electronics. The catalog supplies product IDs and ranking so the assistant’s recommendations stay in sync with the product cards on screen.

[How the agent handles timeouts, cancellation, and tool limits](https://github.com/Know4Fun/smart-shopping-copilot/blob/174cadcfaab4b5aa1a9f367b87f28d442534c7f2/agent/tests/test_agent_api.py#L544-L729)

### [Meeting Agent for Feishu](https://github.com/Know4Fun/dsh-super-agent-meeting/blob/main/README.en.md) · TypeScript, DeepSeek Harness

This prototype turns meeting transcripts into structured notes. An organizer can pick an action item, submit evidence of completion, and track its review on the same Feishu card.

## Research

I also work on educational AI, particularly how to identify where a student’s reasoning went wrong and how to use that information to choose the next exercise.
