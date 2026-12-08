# Annotate

Annotate is an MCP server with a web page for reviewing what a coding agent writes. The agent sends a plan or a document as Markdown. You read it, mark what should change, and send the review back. The agent revises, and every earlier revision stays where it was.

![A plan review with the annotation popup open and a saved comment in the Annotations panel](https://github.com/YannikG/annotate-mcp/raw/main/docs/images/review.webp)

A plan is something you approve before the agent builds it. A document, such as an audit or a report, stays open across many rounds, and you accept a revision instead of approving it. Both live in a project, one per working directory.

Annotate speaks MCP, so the agent can be Claude Code, Codex, Cursor, OpenCode, or any other client that can call an MCP server. The idea is close to [opencode-annotate](https://github.com/frontendxlab/opencode-annotate).

## Quick start

1. Run the server from the Docker image:

   ```bash
   docker run -d --name annotate --restart unless-stopped --read-only --tmpfs /tmp \
     -p 127.0.0.1:24173:24173 -v annotate-data:/data \
     ghcr.io/yannikg/annotate-mcp:latest
   ```

2. Connect your agent. For Claude Code:

   ```bash
   claude mcp add --scope user --transport http annotate http://127.0.0.1:24173/mcp
   ```

3. Ask the agent for a plan. It calls `annotate_plan` and gives you a review link. Everything it sent is also at http://127.0.0.1:24173.

The [installation guide](Installation-guide) covers Compose, updates, story hosts, and the setup for each agent, including the rule that makes the agent use Annotate. Then add the [agent skills](Agent-skills).

## Guides

- [Review a plan](Review-a-plan): annotate, answer decisions, request changes or approve.
- [Review a document](Review-a-document): accept, lock sections, make it read-only, use folders and drag documents into them.
- [Images and diagrams](Images-and-diagrams): stored pictures and Mermaid diagrams.
- [References, figures, and tables](References-figures-and-tables): numbered sources and captions.
- [Compare revisions](Compare-revisions): what changed since the last round.
- [Export](Export): the HTML report and the Markdown download.
- [Dashboard and projects](Dashboard): the start page and the project pages.
- [Search](Search): jump to any project, plan, or document with Cmd+K or Ctrl+K.
- [Agent skills](Agent-skills): teach the agent to write for Annotate.
- [MCP tools](MCP-tools): what each tool does.
- [Troubleshooting](Troubleshooting): common errors and what to do.

People changing Annotate start at the [development guide](Development-guide). Issues and pull requests are in the [contribution guide](Contribution-guide).
