# Vibe2A

Open-source tools for [Vibe2A by TriFused](https://vibe2a.com), which grades a
live website from A to F for SEO, security headers, performance, structure and
AI readiness, and tells you how to fix each issue.

This repository has the **GitHub Action** and the **CLI and local MCP server**.
The grading service itself runs at vibe2a.com.

| | |
|---|---|
| Website and free grader | https://vibe2a.com |
| Grading standard (every check and point) | https://github.com/Trifused/vibe2a-grading-standard |
| Grading rubric (one table, with what each check is worth) | https://github.com/Trifused/vibe2a-grading-standard/blob/main/RUBRIC.md |
| Claude Code plugin (`/vibe2a`) | https://github.com/Trifused/vibe2a-claude |
| OpenAI Codex plugin (`$vibe2a`) | https://github.com/Trifused/vibe2a-codex |
| npm package | https://www.npmjs.com/package/vibe2a |
| Docs | https://vibe2a.com/docs |

## GitHub Action

Grades a URL on every pull request, posts a scorecard comment (updated on
re-runs, not repeated), writes the step summary, and can fail the check when
the score drops below a threshold.

```yaml
name: Vibe2A Website Grade

on:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: write   # only needed for the PR comment

jobs:
  vibe2a-grade:
    runs-on: ubuntu-latest
    steps:
      - name: Grade live URL with Vibe2A
        uses: Trifused/vibe2a@v1
        with:
          url: "https://yourdomain.com"
          fail-under: "80"
          api-key: ${{ secrets.VIBE2A_API_KEY }}   # optional
```

No checkout step is needed. Point `url` at a deployed preview or production
site: Vibe2A grades live pages, not files in the repository.

### Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `url` | Yes | | Public HTTP or HTTPS URL to grade |
| `fail-under` | No | | Minimum overall score (0 to 100) to pass |
| `api-key` | No | | Vibe2A API key for higher limits (store it in GitHub Secrets) |
| `api-url` | No | `https://vibe2a.com` | API base URL |
| `refresh` | No | `false` | Skip the 10-minute result cache |
| `comment-on-pr` | No | `true` | Post or update the PR scorecard comment |
| `github-token` | No | `${{ github.token }}` | Token used for the PR comment |

### Outputs

`score` (0 to 100), `grade` (A to F), `report-url`, and `passed` (`true` or
`false`).

## CLI and local MCP server

```bash
npx vibe2a grade example.com
```

```bash
npx vibe2a grade example.com --json --fail-under 80
```

Add it to Claude Code as a local MCP server:

```bash
claude mcp add vibe2a -- npx -y vibe2a mcp
```

The source is in [`cli/`](cli). See [cli/README.md](cli/README.md) for flags
and exit codes. Anonymous use allows 5 scans per 10 minutes; a free API key
raises the limit.

## Privacy

The action and the CLI send the URL you grade (and your API key, if you set
one) to vibe2a.com. They send nothing from your repository. See
https://vibe2a.com/privacy.

## Development

```bash
node --test index.test.mjs
```

```bash
cd cli && npm ci && npm test
```

The CLI here is published to npm as `vibe2a`. The `main` branch can be ahead of
the latest npm release.

## License

[MIT](LICENSE). The Vibe2A grading service and website are not open source.
