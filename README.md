# NewsLinker Newsroom

Search Korean reporting, browse ranked news and industry briefs, and trace a story back to its sources. NewsLinker Blocks pairs reported figures with coverage timelines and links to the underlying evidence.

한국 뉴스의 첫 보도와 후속 기사를 비교하고, 언론사별 보도 시각과 원문 링크를 확인하는 읽기 전용 MCP 서버입니다.

[한국어 연결 안내](https://newslinker.co.kr/connect?lang=ko) · [Install in your AI app](CONNECT.md) · [Tools and permissions](TOOLS.md)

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
| `analyze_story` | Coverage differences, attributed claims and a timeline. Keep related coverage separate from the event. |
| `prepare_interview` | Evidence-linked interview questions. No contact or call is made. |
| `get_insurance_brief` | Korean insurance reporting, dated statistics and policy timelines. |
| `compare_brand_evidence` | Dated comparisons within a product category. Keep the original unit, metric and source. |
| `news_trends` | Coverage rankings. Cite the list, position, cutoff in Seoul time and edition link. The ranking measures reporting activity. |

Try asking “Show the NewsLinker Blocks charts and timeline for Korean insurance coverage, with the cited sources.”

For reviewed evidence with paragraph references, use the separate [NewsLinker Blocks connector](https://github.com/NJ-A2A/korea-news-blocks-mcp). Ask it to trace a claim to the publisher, date and specific paragraph. The Newsroom connector listed here only reads public records.

[NewsLinker](https://newslinker.co.kr) · [Support](https://newslinker.co.kr/policies/contact) · [Privacy](https://newslinker.co.kr/privacy) · [Terms](https://newslinker.co.kr/policies/terms)
