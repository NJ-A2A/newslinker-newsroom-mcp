# NewsLinker Newsroom

Search Korean reporting, browse ranked news and industry briefs, and trace a story back to its sources. NewsLinker Blocks pairs reported figures with coverage timelines and links to the underlying evidence.

[Tool inputs, permissions, review examples and error handling](TOOLS.md)

## Install the extension

**Gemini CLI**

```sh
gemini extensions install https://github.com/NJ-A2A/newslinker-newsroom-mcp
```

**Qwen Code**

```sh
qwen extensions install https://github.com/NJ-A2A/newslinker-newsroom-mcp
```

**Other MCP clients**

Use `https://newslinker.co.kr/api/mcp` with Streamable HTTP. The public connector is read-only and requires no account. Hosts that support MCP Apps can render the interactive coverage card. The result also contains structured evidence when a client uses a text interface. Charts are available when the sources support a comparison.

| Tool | What it returns |
| --- | --- |
| `news_board` | Ranked Korean news and official releases |
| `news_by_industry` | Industry briefs and source links |
| `search_news` | Headlines and source references |
| `get_story` | Reports covering a specific event |
| `visualize_coverage` | Blocks charts, a timeline, and linked evidence |
| `writing_rules` | Guidance for source-based Korean and Chinese reporting |

Try asking “Show the NewsLinker Blocks charts and timeline for Korean insurance coverage, with the cited sources.”

For reviewed evidence with paragraph references, use the separate [NewsLinker Blocks connector](https://github.com/NJ-A2A/korea-news-blocks-mcp). Ask it to trace a claim to the publisher, date and specific paragraph. The Newsroom connector listed here only reads public records.

[NewsLinker](https://newslinker.co.kr) · [Support](https://newslinker.co.kr/policies/contact) · [Privacy](https://newslinker.co.kr/privacy) · [Terms](https://newslinker.co.kr/policies/terms)
