# Jack's SEO MCP

An SEO workspace and MCP connector that brings keyword research, live Google SERP data, and quality-gated AI content writing into Claude, Cursor, or any MCP client.

Website: [jacks-seo.com](https://jacks-seo.com)

Most "AI SEO" tools hand your agent a raw keyword API and hope for the best. Jack's SEO MCP does the opposite: it gives your agent a real business profile, live search data, a brief to write against, and deterministic quality gates, so what comes back reads like a person wrote it, not a content mill.

> This repository is the public documentation and connection guide. The product is a hosted service; you connect to it with a personal connector URL. There is nothing to install or build.

## What you can do

- **Research real demand** for your topic (volume, difficulty, and intent) using managed keyword and SERP data, no API keys of your own required.
- **Mine real language** from discussions so your content answers the questions people actually ask, with sources.
- **Build a business profile** once (positioning, voice, insider vocabulary, real problems, proof) and reuse it across everything you write.
- **Get a brief, not a blank page.** Your agent receives the structural requirements, playbook guidance, cross-link targets, and a judgment checklist for each piece.
- **Gate the output.** Deterministic quality checks catch AI slop, banned phrases, thin structure, and missing internal links before anything ships.

## Tools

The connector exposes these tools to your agent.

### Projects and profile

| Tool | What it does |
| --- | --- |
| `create_project` | Create a new workspace for a business or site. |
| `list_projects` | List your workspaces. |
| `set_active_project` | Choose which workspace the session works in. |
| `update_project` | Update a workspace's name, repo path, or site URL. |
| `delete_project` | Remove a workspace. |
| `get_profile` | Read the active workspace's business profile. |
| `update_profile` | Update positioning, voice, vocabulary, real problems, and proof (shallow merge). |
| `scan_repo` | Scan a codebase to enrich the profile with real product detail. |
| `scan_content` | Scan existing content to learn voice and internal-link targets. |

### Research

| Tool | What it does |
| --- | --- |
| `research_keywords` | Return demand, difficulty, and intent for candidate keywords, sorted by opportunity, and surface the gap between how you talk and how buyers search. |
| `mine_discussions` | Pull real problems and real phrasing from live discussions, with sources. |

### Writing and quality

| Tool | What it does |
| --- | --- |
| `get_writing_context` | Return the brief for a confirmed keyword: profile, structural requirements, playbook, cross-links, and the judgment checklist. |
| `save_article` | Save a finished article to the workspace. |
| `list_articles` | List saved articles. |
| `run_gates` | Run deterministic quality gates over a draft and report what fails. |

### Guided workflows (prompts)

| Prompt | What it does |
| --- | --- |
| `build_business_profile` | Walks your agent through interviewing you and building the profile. |
| `write_seo_article` | Runs the full research, brief, write, gate, and save flow for an article. |
| `write_body_copy` | Runs the brief, write, and gate flow for marketing or landing copy. |

## Connect

You connect with a personal connector URL from your dashboard. It looks like:

```
https://jacks-seo.com/api/mcp/YOUR_TOKEN
```

Get yours at [jacks-seo.com](https://jacks-seo.com) under **Dashboard → Account → MCP connector**. Keep the token secret; anyone with the URL can use your workspace.

### Claude Code

```bash
claude mcp add --transport http jacks-seo https://jacks-seo.com/api/mcp/YOUR_TOKEN
```

### Cursor

Add to `.cursor/mcp.json` in your project (or `~/.cursor/mcp.json` for all projects):

```json
{
  "mcpServers": {
    "jacks-seo": {
      "url": "https://jacks-seo.com/api/mcp/YOUR_TOKEN"
    }
  }
}
```

### Claude Desktop

Settings → Connectors → **Add custom connector**, then paste your connector URL. If your version does not support remote connectors yet, use `mcp-remote` in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "jacks-seo": {
      "command": "npx",
      "args": ["mcp-remote", "https://jacks-seo.com/api/mcp/YOUR_TOKEN"]
    }
  }
}
```

Once connected, ask your agent to build a business profile, then to research and write an article. It will call the tools in the right order for you.

## How it works

Jack's SEO MCP does not run its own language model. Your agent does the writing; the connector supplies the business profile, the managed search data, the brief, and the quality gates. Keyword and SERP data are managed for you, so you do not need to bring or pay for separate data APIs.

## Pricing

Plans start at $9/month and include managed keyword and SERP data. See [jacks-seo.com](https://jacks-seo.com) for current tiers and limits.

## Links

- Website and sign-up: [jacks-seo.com](https://jacks-seo.com)
- Blog: [jacks-seo.com/blog](https://jacks-seo.com/blog)

## License

The documentation in this repository is released under the MIT License. The Jack's SEO MCP hosted service is a commercial product.
