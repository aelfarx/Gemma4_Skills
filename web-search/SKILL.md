---
name: web-search
description: Search the web for current information, recent news, live data, or anything that may have changed since the model's training. Use this when the user asks about recent events, current prices, today's news, sports scores, or any time-sensitive facts.
metadata:
  require-secret: true
  require-secret-description: "Enter your Brave Search API key. Get a free one at https://api.search.brave.com — click 'Sign up' then go to API Keys."
  homepage: https://api.search.brave.com
---

# Web Search

## Examples
- "What's in the news today?"
- "What is the current price of gold?"
- "Who won the game last night?"
- "Search the web for the latest iPhone release"

## Instructions

When the user asks about recent events, current facts, or anything that may require live data, call the `run_js` tool with the following exact parameters:
- script name: `index.html`
- data: A JSON string with the following field:
  - query: String. A clear, specific search query based on the user's question. Include relevant details like dates or context if helpful.

After receiving results, use them to answer the user's question. Summarize clearly and mention that the information came from a live web search.
