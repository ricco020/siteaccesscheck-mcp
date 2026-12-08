# Site Access Check MCP server (remote)

Hosted MCP server that runs an automated WCAG 2.2 accessibility scan of any public URL with axe-core in a real headless Chrome.

- **Endpoint:** `https://siteaccesscheck.com/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Official MCP Registry id:** `com.siteaccesscheck/a11y-scan`
- **Homepage:** [siteaccesscheck.com](https://siteaccesscheck.com/) (same scanner in the browser, no sign-up)

This repository documents the hosted endpoint. There is nothing to install or run locally.

## Tools

### `scan_accessibility`

Run an automated WCAG 2.2 scan on a public URL. Waits up to 40 s and returns the violated rules with severity and number of failing elements. Pages behind bot challenges are reported as blocked, not as clean. If the scan is still running, call `get_scan_result` with the returned id.

| Argument | Type | Description |
| --- | --- | --- |
| `url` | string, required | Public http(s) URL to scan |

### `get_scan_result`

| Argument | Type | Description |
| --- | --- | --- |
| `id` | string, required | Scan id returned by `scan_accessibility` |

## Connect

**Claude Code**

```bash
claude mcp add --transport http siteaccesscheck https://siteaccesscheck.com/mcp
```

**mcp.json** (Cursor, VS Code, other clients)

```json
{
  "mcpServers": {
    "siteaccesscheck": {
      "url": "https://siteaccesscheck.com/mcp"
    }
  }
}
```

## Example result (measured 7 December 2026)

Scan of the W3C WAI "BAD" demo page (`https://www.w3.org/WAI/demos/bad/before/home.html`) with axe-core 4.14.1, as returned by `scan_accessibility` on the free tier:

| Rule | Impact | Failing elements |
| --- | --- | --- |
| `image-alt` | critical | 33 |
| `select-name` | critical | 1 |
| `link-name` | serious | 7 |
| `color-contrast` | serious | 2 |
| `target-size` | serious | 2 |
| `html-has-lang` | serious | 1 |

The free tier stops at rule, impact and count. The paid report adds, for each failing element, its CSS selector, the HTML snippet and the suggested fix.

## In CI (GitHub Actions)

The same scan runs as a GitHub Action that fails the job above a chosen impact and writes the failed rules to the job summary: [ricco020/wcag-scan-action](https://github.com/ricco020/wcag-scan-action).

```yaml
- uses: ricco020/wcag-scan-action@v1
  with:
    url: https://www.example.com/
    fail-on: serious
```

## Blocked pages

Many large sites answer headless browsers with a bot challenge (Cloudflare "Just a moment", "Attention Required", HTTP 403). Scanning that page instead of the real one gives a meaningless "0 violations". The server detects it (HTTP status, challenge title, or a near-empty DOM with no real text) and returns an error instead of a result. Small but real pages, such as `https://example.com/`, are scanned normally.

## Limits and pricing

- Free: 10 scans per day per IP, no sign-up. Returns the violated rules and their counts.
- Full report (49 EUR, one URL): every violation with its selector, HTML snippet and fix.
- Weekly monitoring (19 EUR/month/site): a fresh scan every week with a dated history.

Automated scans cover only part of the WCAG criteria. This is not legal advice.

## License

Documentation under MIT. The hosted service is operated by siteaccesscheck.com.
