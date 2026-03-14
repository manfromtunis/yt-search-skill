# yt-search

Search YouTube directly from Claude Code using `/yt-search`. Returns structured results with titles, channels, view counts, duration, and links.

## Install

```bash
npx skills add manfromtunis/yt-search-skill@yt-search -g -y
```

Or manually copy `skill.md` to `~/.claude/skills/yt-search/skill.md`.

## Usage

```
/yt-search claude code tutorial
/yt-search react server components 2026
/yt-search top 5 results for AI agents
```

## Requirements

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — install with `pip install yt-dlp`
- Python 3

## How It Works

Uses `yt-dlp` to search YouTube (`ytsearch` extractor) and returns JSON results formatted as a markdown table:

| # | Title | Channel | Views | Duration | Link |
|---|-------|---------|-------|----------|------|
| 1 | Video Title | Channel Name | 303K | 35:49 | [Watch](url) |

- Default: 10 results per search
- No API key needed
- Works on Windows, macOS, Linux

## License

MIT
