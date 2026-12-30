# NewsLinker Newsroom tool guide

Use this connector to compare Korean reporting and trace a claim back to the publisher. One event identifier lets readers follow multiple reports about the same event. The coverage view pairs the dates with the supporting evidence.

## Connection and permissions

- Production endpoint `https://newslinker.co.kr/api/mcp` over Streamable HTTP. The compatibility endpoint `https://newslinker.co.kr/mcp` serves the same tools.
- The public service requires no NewsLinker account, subscription, API key or OAuth scopes. An MCP client may have its own access requirements. No test credentials are needed for the workflows below.
- Send one JSON-RPC request per HTTP POST with `Content-Type: application/json`. Use `tools/list` to obtain the current argument schemas and annotations. See the [server card](https://newslinker.co.kr/.well-known/newsroom-server-card.json) for supported protocol versions.
- All eleven tools are read-only and non-destructive. None performs a sensitive write. They cannot access drafts, edit an outline, send messages, place calls, or publish a story. A link to an action only opens the corresponding page. The [Blocks 2.0 connector](https://github.com/NJ-A2A/korea-news-blocks-mcp) provides read-only evidence lookup.
- Use public search terms. Do not send secrets, personal data, or private manuscripts. NewsLinker processes the supplied arguments to retrieve public records or return editorial guidance. Copies retained in an external app are managed in that app. See the [privacy policy](https://newslinker.co.kr/privacy?lang=ko) and [support page](https://newslinker.co.kr/policies/contact?lang=ko) for data handling and rights requests.

## Tools

| Tool | Inputs | What to expect |
| --- | --- | --- |
| `news_board` | Optional `list`, `limit`, `date`. Try `{"list":"live","limit":4}`. | Ranked or recent records, dates and source links. The official list covers releases and filings. |
| `news_by_industry` | Optional `industry`, `date`. Try `{"industry":"tech"}`. | An industry brief with themes and news records. Omit the industry to see available categories. |
| `search_news` | Optional `query`, `source`, `period`, `sort`, `page`. Try `{"query":"보험","period":"15d"}`. | Matching headlines, publishers and links. Use event identifiers from the results to inspect coverage. |
| `get_story` | Required `event` from a current result, optional `limit`. | Reporting on that event with source references. Some records have only headline metadata. |
| `visualize_coverage` | Use a returned `event` alone or choose a keyword with `query`, optional `and`, or a `beat`. Try `{"beat":"insurance"}`. | A Korea-time timeline and linked evidence. Charts appear only when there are comparable figures. Text clients can use the structured data without the interactive view. |
| `writing_rules` | Required `job`. Try `{"job":"draft"}`. | Editorial guidance for the requested writing task. No manuscript is needed. |
| `analyze_story` | Use a current `event`. Follow `next` and request related evidence separately. | Coverage differences, attributed claims and a timeline. Keep related coverage separate from the event. |
| `prepare_interview` | Use the same `event` as for the story. | Evidence-linked interview questions. No contact or call is made. |
| `get_insurance_brief` | Optional `path`. | Korean insurance reporting, dated statistics and policy timelines. |
| `compare_brand_evidence` | Try `{"category":"두부"}`. | Dated comparisons within a product category. Keep the original unit, metric and source. |
| `news_trends` | Try `{"limit":3}`. Omit `at` for the latest snapshot. | Coverage rankings. Cite the list, position, cutoff in Seoul time and edition link. The ranking measures reporting activity. |

## Review workflow

1. Ask for four recent reports. Select one that carries an event identifier and pass that value to `get_story`. Compare the publisher names, reporting times and original URLs. Report a single source honestly if only one outlet is present.
2. Search for `보험` over 15 days. Request the insurance timeline with `visualize_coverage`. Keep publication dates distinct from policy dates. Preserve the source, period and units for every figure. An empty chart array is valid.
3. Request the technology brief and the drafting rules. Check that the result contains public records or guidance and that nothing was saved to a user account.

Use paraphrases as summaries. If only a headline is available, label it accordingly. When a response identifies a limited snapshot, preserve that qualification.

## Limits and error handling

Newsroom accepts a JSON request of up to 64 KiB and limits a tool answer to 100,000 characters. The current application limit is 90 news reads per 60 seconds for each endpoint path on each Worker instance. The service can also encounter upstream limits.

| Signal | Client action |
| --- | --- |
| HTTP 400, 405, 413 or 415 | Check the JSON-RPC envelope, POST method, size and JSON content type. Send one request at a time. |
| JSON-RPC error or a tool result with `isError` | Check the error before using the result. Read the input schema and correct invalid arguments. A successful HTTP response alone does not establish that the tool succeeded. |
| Temporary unavailability, timeout or pending results | Wait briefly and retry a bounded query. When rate-limited, wait at least one minute. Report persistent failures to the user. |
| Empty or incomplete results | Narrow the time range, try a Korean keyword, and verify the source links. Avoid inferring that an event never occurred. |

[Newsroom](https://newslinker.co.kr/) · [Connection guide](https://newslinker.co.kr/connect?lang=ko) · [Terms](https://newslinker.co.kr/policies/terms?lang=ko)
