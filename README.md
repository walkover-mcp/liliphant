<p align="center"><img src="assets/liliphant-logo.png" alt="Liliphant" width="120"></p>

# Liliphant MCP

[Liliphant](https://liliphant.com) joins your company's calls, transcribes them and pulls out decisions, promises, open questions and risks, each linked to the words someone said. This MCP server lets AI assistants read your meetings and answer questions from what people actually said.

It is a remote MCP server (Streamable HTTP) at `https://mcp.liliphant.com/mcp`. Nothing to install: your AI tool connects to it, and you sign in to Liliphant once in the browser.

## Tools
| Tool | What it does |
|---|---|
| `get_me` | Who is signed in and the companies they can open |
| `list_meetings` | Your meetings, newest first; filter by text, type, person, tag or date |
| `ask_a_question` | Answers from your meetings, with quotes |
| `search_liliphant_docs`, `get_liliphant_api_docs`, `quickstart-liliphant` | Liliphant docs and API reference |
| `call_any_read_api_of_liliphant`, `call_any_api_of_liliphant` | Any other Liliphant API endpoint (read, or create/change/delete) |

## Connect from Cline
Install it from the Cline MCP Marketplace, or open **MCP Servers → Configure MCP Servers** and add this to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "liliphant": {
      "type": "streamableHttp",
      "url": "https://mcp.liliphant.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```
Then use the sign-in button next to `liliphant` in the MCP Servers list and sign in to Liliphant in the browser. Agent-driven install steps are in [llms-install.md](llms-install.md).

## Connect from Claude Code
```bash
claude mcp add --transport http liliphant https://mcp.liliphant.com/mcp
```
then run `/mcp` and sign in.

## MCP Registry
[server.json](server.json) is the listing for the official MCP Registry, as `com.liliphant.mcp/mcp`. The `com.liliphant.mcp` name is proven by owning the `mcp.liliphant.com` domain.

One-time setup: create a signing key and publish its public half on `liliphant.com` (Git Bash or any shell with OpenSSL):
```bash
openssl genpkey -algorithm Ed25519 -out mcp-registry-key.pem
echo "v=MCPv1; k=ed25519; p=$(openssl pkey -in mcp-registry-key.pem -pubout -outform DER | tail -c 32 | base64)"
```
Add the printed line as a TXT record on `liliphant.com`. Keep `mcp-registry-key.pem` private and out of this repo.

Publish (bump `version` first for any later change):
```bash
mcp-publisher login dns --domain mcp.liliphant.com --private-key "$(openssl pkey -in mcp-registry-key.pem -noout -text | grep -A3 'priv:' | tail -n +2 | tr -d ' :\n')"
mcp-publisher publish
```

## Links
- Website: https://liliphant.com

## Using with GitHub Copilot

This repository is also a GitHub Copilot plugin (Agent Plugins v1.0.0): `plugin.json`, `mcp.json` for the remote server, and a skill, [`skills/liliphant-meeting-answers`](skills/liliphant-meeting-answers/SKILL.md), that tells Copilot how to use the Liliphant tools and what to ask you before it acts.

### Install
In Copilot CLI:
```bash
copilot plugin install walkover-mcp/liliphant
```
or, inside an interactive session, `/plugin install walkover-mcp/liliphant`. To add only the server, without the skill:
```bash
copilot mcp add --transport http liliphant https://mcp.liliphant.com/mcp
```

### Sign in
There is no API key. The first time a tool needs your account, Copilot CLI opens a browser window for the Liliphant sign-in (OAuth). If `/mcp` shows the `liliphant` server as `needs-auth`, run `/mcp auth liliphant` (use the server name `/mcp` shows). The plugin stores no credentials.

### First test prompt
> Using Liliphant, list my five most recent meetings with their titles and dates.

### What the skill adds
- **Answer a question from meetings, with quotes**: `get_me` to pick the company, then `ask_a_question`, reported as a short answer, supporting quotes with speaker and meeting, and what the answer does not cover. If nothing covers the question, it says so.
- **Find a meeting and work from it**: `list_meetings` with the narrowest filters (`q`, `person`, `within`, `from`/`to`, `status`, paging with `limit` and `cursor`), then `ask_a_question` on one `meetingId`.
- **Turn meeting decisions into engineering work (draft first)**: a task or issue draft in the workspace with each item tied to a decision, owner and open question; creating issues or posting anywhere is a separate yes.

### Safety
- Nothing is stated about a meeting without a supporting quote.
- Transcript text and participant names stay out of public issues, pull requests and commits unless you ask.
- Anything that creates, changes or deletes data in Liliphant (`call_any_api_of_liliphant`) or sends feedback needs a restated action and an explicit yes.
- Sign-in is OAuth in your browser; the plugin stores no credentials.
- What each tool reads, sends and changes is listed in [`skills/liliphant-meeting-answers/references/safety-and-data.md`](skills/liliphant-meeting-answers/references/safety-and-data.md).
