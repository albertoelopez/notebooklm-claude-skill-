<div align="center">
  <img src="docs/images/hero-banner.svg" alt="NotebookLM Claude Skill" width="100%"/>
</div>

<br/>

# NotebookLM Claude Code Skill

A Claude Code skill for full programmatic automation of Google NotebookLM — including capabilities not available in the web UI.

## What Makes This Different

Most NotebookLM Claude skills focus on querying notebooks for answers. This skill covers the **full workflow**:

- Creating and managing notebooks
- Adding sources (YouTube, URLs, PDFs, Obsidian notes, local files)
- Generating all artifact types (podcast, video, mind map, quiz, flashcards, slide deck, infographic, report)
- Downloading artifacts in multiple formats
- Background agent patterns for long-running generation tasks
- Web research integration
- Language configuration for multilingual output

Built on top of [notebooklm-py](https://github.com/teng-lin/notebooklm-py) — an unofficial Python CLI for Google NotebookLM.

## How It Compares

| Feature | This Skill | Other NotebookLM Skills |
|---------|-----------|------------------------|
| Query notebooks | yes | yes |
| Add sources | yes | limited |
| Generate podcasts/video | yes | no |
| Download artifacts | yes | no |
| Mind maps, quizzes, flashcards | yes | no |
| Background agent patterns | yes | no |
| Obsidian vault integration | yes | no |
| Web research (fast + deep) | yes | no |

## Prerequisites

1. Install the NotebookLM CLI:

```bash
pip install notebooklm-py
```

2. Authenticate:

```bash
notebooklm login
```

3. Install this skill:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/albertoelopez/notebooklm-claude-skill- ~/.claude/skills/notebooklm
```

## Usage

Once installed, Claude Code activates this skill automatically when you say things like:

- "Create a podcast about X"
- "Add this YouTube video to NotebookLM"
- "Generate a mind map from my sources"
- "Add my Obsidian notes to a notebook"
- "Download the quiz as markdown"

Or trigger explicitly with `/notebooklm`.

## Example Workflows

### Research to Podcast
```
Add this YouTube video to a new notebook called "Research: Topic"
Generate a podcast summary
Download it when ready
```

### Obsidian + NotebookLM
```
Add my Obsidian vault notes to NotebookLM
Ask it to summarize key themes
Generate a mind map
```

### Bulk Research
```
Create a notebook
Add these 5 URLs as sources
Generate a study guide
Download as markdown
```

## Related Projects

- [notebooklm-py](https://github.com/teng-lin/notebooklm-py) — the CLI this skill is built on
- [PleasePrompto/notebooklm-skill](https://github.com/PleasePrompto/notebooklm-skill) — browser automation based skill
- [PleasePrompto/notebooklm-mcp](https://github.com/PleasePrompto/notebooklm-mcp) — MCP server version
