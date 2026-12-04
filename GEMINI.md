# Liliphant

Liliphant joins your meetings and remembers the work across all of them. Most tools stop at one transcript. Liliphant connects every conversation, so you can ask what was decided, who promised what, what changed since the first meeting, or what's still blocked. Every answer comes with the exact quote, the speaker and the meeting it came from, and if something is unclear, Liliphant tells you. Open promises and unanswered questions stay in view until someone marks them done, and your team's recurring questions keep answers that update after every meeting. Set up follow-ups in plain language, review every draft before it goes out, and see your own meetings, your team's, or the whole company's in one place.

## MCP server

- URL: `https://mcp.liliphant.com/mcp` (Streamable HTTP)
- Auth: OAuth (protected-resource metadata published); initialize and tools/list work without sign-in

When a tool needs a signed-in account, complete the browser sign-in that Gemini CLI opens. To sign in again, run `/mcp auth liliphant`.

## Tools

The live tools from this server are:

- `search_liliphant_docs`
- `get_liliphant_api_docs`
- `call_any_read_api_of_liliphant`
- `call_any_api_of_liliphant`
- `get_me`
- `list_meetings`
- `ask_a_question`
- `quickstart-liliphant`

Use only these tools. Do not assume other capabilities.

## Links

- Website: https://liliphant.com/
- Product MCP repo: https://github.com/walkover-mcp/liliphant
- Privacy: https://liliphant.com/help/privacy-policy
