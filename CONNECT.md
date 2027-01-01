# NewsLinker Newsroom · AI 앱에 연결하기

## Optional sign-in for ChatGPT and Claude

Add a custom remote MCP connector with this URL if you want usage credited to your NewsLinker account.

```text
https://newslinker.co.kr/mcp/oauth
```

Sign in to NewsLinker and approve the read-only connection. Your client can renew access automatically. The connection expires after 90 days without renewal. You can [review or revoke your connection](https://newslinker.co.kr/mcp-auth/connections?lang=ko) at any time.

The anonymous addresses in this guide are still available.

한국 뉴스의 첫 보도와 후속 기사를 비교하고, 언론사별 보도 시각과 원문 링크를 확인하는 읽기 전용 MCP 서버입니다.

공개 검색어만 입력하세요. 개인 정보나 미공개 자료를 보내지 마세요. 각 AI 앱의 요금제와 사용 권한에 따라 추가 메뉴가 달라질 수 있습니다.

> 최근 반도체 뉴스에서 같은 사건을 다룬 두 매체의 보도를 비교해 줘. 보도 시각과 원문 링크를 붙이고, 한 곳만 확인되면 그대로 알려 줘.

## Remote MCP

Add **newslinker** as a remote server. Choose **Streamable HTTP** and **no authentication**. If this URL is already present, reuse the connection. Review permissions in your app before enabling tools.

```text
https://newslinker.co.kr/api/mcp
```

## Claude · Genspark · Perplexity

- [Claude 공식 디렉터리에서 NewsLinker Newsroom 열기](https://claude.ai/directory/newslinker-newsroom). 같은 주소로 이미 연결했다면 기존 연결을 사용하세요.
- [젠스파크](https://www.genspark.ai/helpcenter/connectors-and-integrations)에서 입력창의 **+ → 커넥터 → 추가 → Community & Custom → Add new MCP server**를 선택하세요. 이름에 **NewsLinker Newsroom**, URL에 위 주소를 입력하고 Streamable HTTP를 선택합니다. 요청 헤더를 비워 둔 채 추가한 뒤 Connected에서 도구 11개를 확인하세요.
- [Perplexity 플러그인](https://www.perplexity.ai/plugins)에서 **사용자 지정 항목 추가 → 플러그인 또는 스킬 업로드**로 [NewsLinker Korea ZIP](https://github.com/NJ-A2A/korea-news-blocks-mcp/releases/download/bundle-2027.01.01/newslinker-korea.zip)을 그대로 올리세요. 이 파일 하나로 Newsroom과 Blocks가 함께 설치됩니다. 각 커넥터에서 읽기 전용 도구 11개와 6개를 확인하세요. 두 서버가 이미 연결돼 있으면 다시 설치할 필요가 없습니다.

The [Perplexity plugin](https://github.com/NJ-A2A/korea-news-blocks-mcp/releases/download/bundle-2027.01.01/newslinker-korea.zip) combines both public servers and one Korean news research skill. Review the three files inside before installing. It has no executable scripts, credentials or hooks. Use **Plugins → Add custom → Upload plugin or skill**. For a single server, use [Add MCP connector](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors) if available, or import [this repository](https://github.com/NJ-A2A/newslinker-newsroom-mcp) from GitHub.

## Other apps

- [Manus](https://help.manus.im/en/articles/12231777-how-can-i-use-manus-connectors) · Use a custom MCP connector if your workspace allows it.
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
