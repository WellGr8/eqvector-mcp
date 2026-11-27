# EQVector MCP

**Personality assessment and self-discovery for AI assistants.** Learn MBTI types, explore compatibility and Enneagram wings, and take an anonymous 24-question learning assessment in English or Thai.

This repository holds the public documentation and the MCP Registry `server.json` for the hosted EQVector MCP server. The server itself is hosted; there is nothing to install or build.

- Server URL (streamable HTTP): `https://api.eqvector.com/mcp`
- Registry name: `io.github.WellGr8/eqvector`
- Website and developer docs: https://eqvector.com/developers
- Privacy: https://eqvector.com/developers/privacy
- No account or API key required. An optional `X-API-Key` header raises the hourly quota.

> Not a clinical diagnosis. Do not use for hiring, screening, or any decision about a person.

## Tools (9)

| Tool | What it does |
|---|---|
| `start_quiz` | Start an anonymous 24-question assessment session (`en` or `th`). |
| `answer_question` | Submit choice A or B for the current question. Re-answering overwrites the stored answer. |
| `get_result` | Get the four-letter summary, a short description, a confidence label, and a link to the full 140-question test. |
| `get_type_info` | Explain one of the 16 MBTI types. |
| `compare_types` | Compare two MBTI types. |
| `compatibility` | Work, love, and friendship fit between two MBTI types. |
| `enneagram_wing_info` | Explain one Enneagram wing (for example 4w5). |
| `search_by_type` | List public figures and fictional characters of one MBTI type. |
| `lookup_celebrity` | Look up a public figure or fictional character and their MBTI and Enneagram types. |

All tools carry MCP annotations. Seven are read-only. `start_quiz` and `answer_question` write only to an anonymous session and are not destructive.

## Prompts (3)

- `find_my_type`
- `compare_me_with_celebrity`
- `explain_type`

## Resources

17 read-only resources under `eqvector://`, for example `eqvector://types`.

## Install

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → Add custom connector → URL `https://api.eqvector.com/mcp`.

Claude Code:

```bash
claude mcp add --transport http eqvector https://api.eqvector.com/mcp
```

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "eqvector": {
      "url": "https://api.eqvector.com/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "eqvector": {
      "type": "http",
      "url": "https://api.eqvector.com/mcp"
    }
  }
}
```

## Privacy in short

- Anonymous sessions only. No name, email, or IP address is stored with the answers.
- Answers expire after 24 hours unless the person explicitly opts in.
- Requests are rate limited.
- Full details: https://eqvector.com/developers/privacy (plain text: https://eqvector.com/public-api-privacy.txt)

The full report, Enneagram, Tritype, and AI Coach stay on eqvector.com.

## Contact

contact.eqvector@gmail.com

## License

MIT for the documentation and configuration in this repository. See [LICENSE](LICENSE).
