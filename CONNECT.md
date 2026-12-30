# NewsLinker Newsroom · AI 앱에 연결하기

한국 뉴스의 첫 보도와 후속 기사를 비교하고, 언론사별 보도 시각과 원문 링크를 확인하는 읽기 전용 MCP 서버입니다.

공개 검색어만 입력하세요. 개인 정보나 미공개 자료를 보내지 마세요. 각 AI 앱의 요금제와 사용 권한에 따라 추가 메뉴가 달라질 수 있습니다.

> 최근 반도체 뉴스에서 같은 사건을 다룬 두 매체의 보도를 비교해 줘. 보도 시각과 원문 링크를 붙이고, 한 곳만 확인되면 그대로 알려 줘.

## Remote MCP

Add **newslinker** as a remote server. Choose **Streamable HTTP** and **no authentication**. If this URL is already present, reuse the connection. Review permissions in your app before enabling tools.

```text
https://newslinker.co.kr/api/mcp
```

- [Claude](https://claude.ai/customize/connectors) · Add a custom connector. You can also open the [Newsroom listing](https://claude.ai/directory/newslinker-newsroom).
- [Perplexity](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors) · Plugins → Add custom → Add MCP connector.
- [Genspark](https://www.genspark.ai/helpcenter/connectors-and-integrations) and [Manus](https://help.manus.im/en/articles/12231777-how-can-i-use-manus-connectors) · Use a custom MCP connector if your workspace allows it.
- [웍스AI](https://docs.wrks.ai/admin-help/integrations/internal-systems)와 [QueryPie AIP](https://aip-docs.app.querypie.com/ko/user-guide/special-features/custom-mcp)에서는 관리자가 허용한 범위에서 위 주소로 연결하세요.

## Command line

Choose the line for your client. Use the project directory where you want to work. Codex stores its server in user settings.

```sh
codex mcp add newslinker --url https://newslinker.co.kr/api/mcp
claude mcp add --transport http newslinker https://newslinker.co.kr/api/mcp
gemini mcp add --transport http newslinker https://newslinker.co.kr/api/mcp
qwen mcp add --transport http newslinker https://newslinker.co.kr/api/mcp
```

## Settings snippets

Merge the selected entry into your existing settings. Keep unrelated servers and any review prompts in place.

### VS Code · .vscode/mcp.json

```json
{
  "servers": {
    "newslinker": {
      "type": "http",
      "url": "https://newslinker.co.kr/api/mcp"
    }
  }
}
```

### Cursor / Kiro · mcp.json

```json
{
  "mcpServers": {
    "newslinker": {
      "url": "https://newslinker.co.kr/api/mcp"
    }
  }
}
```

### Zed · settings.json

```json
{
  "context_servers": {
    "newslinker": {
      "url": "https://newslinker.co.kr/api/mcp"
    }
  }
}
```

### OpenCode · opencode.json

```json
{
  "mcp": {
    "newslinker": {
      "type": "remote",
      "url": "https://newslinker.co.kr/api/mcp",
      "enabled": true,
      "oauth": false
    }
  }
}
```

## Check the connection

Use `news_board({"list":"live","limit":1})`. Verify the publisher, time and original link in the tool result. A pasted URL alone does not confirm a working connection. See [tool details](TOOLS.md) for how to handle incomplete results.
