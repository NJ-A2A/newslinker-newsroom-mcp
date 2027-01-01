# NewsLinker Newsroom

Find Korean news, compare how coverage changed and check the numbers against source paragraphs.

[**Compare two reports with NewsLinker Blocks →**](https://blocks.newslinker.co.kr/events/ec343bac6da?utm_source=github_newsroom&utm_medium=readme&utm_campaign=chip_output) · [Connect on NewsLinker](https://newslinker.co.kr/connect?lang=en&utm_source=github_newsroom&utm_medium=readme&utm_campaign=connect#newsroom) · [Get NewsLinker Blocks](https://github.com/NJ-A2A/korea-news-blocks-mcp)

**Did Korean chip production rise or fall?** Compare [a monthly figure](https://blocks.newslinker.co.kr/blocks/ec343bac6da-f9acc7d7?utm_source=github_newsroom&utm_medium=readme&utm_campaign=chip_output) and [an official’s year-over-year estimate](https://blocks.newslinker.co.kr/blocks/ec343bac6da-2078d377?utm_source=github_newsroom&utm_medium=readme&utm_campaign=chip_output). The two reports use different comparison periods. Open the evidence in your browser before connecting an AI app.

뉴스룸에서 보도 흐름을 살펴보고, Blocks에서 수치와 발언이 나온 문단을 확인하세요.

> Search for recent Korean coverage of 반도체. Pick one event, compare the earliest report with a follow-up and cite both outlets. Label any claim you could only find in a headline.

[한국어 연결 안내](https://newslinker.co.kr/connect?lang=ko&utm_source=github_newsroom&utm_medium=readme&utm_campaign=connect#newsroom) · [Install in your AI app](https://newslinker.co.kr/connect?lang=en&utm_source=github_newsroom&utm_medium=readme&utm_campaign=connect#newsroom) · [Tools and permissions](TOOLS.md)

**Optional personal access** · [Connect with your NewsLinker account](https://newslinker.co.kr/connect?lang=ko&utm_source=github_newsroom&utm_medium=readme&utm_campaign=connect#newsroom) · [中文接入](https://newslinker.co.kr/connect?lang=zh&utm_source=github_newsroom&utm_medium=readme&utm_campaign=connect#newsroom)

You can still connect anonymously. For account-level usage records, select **Newsroom** and your client when creating a key. Use the client's secure header settings to send `Authorization: Bearer <personal-key>` to the Newsroom endpoint. Never paste a key into a prompt, URL or repository. [How usage is recorded](https://newslinker.co.kr/privacy?lang=ko)

[**Download the dual MCP bundle for Perplexity →**](https://github.com/NJ-A2A/korea-news-blocks-mcp/releases/download/bundle-2027.01.01/newslinker-korea.zip) · [Release notes](https://github.com/NJ-A2A/korea-news-blocks-mcp/releases/tag/bundle-2027.01.01)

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

Use `https://newslinker.co.kr/api/mcp` with Streamable HTTP. The connector is read-only. Hosts that support MCP Apps can render the interactive coverage card. The result also contains structured evidence when a client uses a text interface. Charts are available when the sources support a comparison.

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
