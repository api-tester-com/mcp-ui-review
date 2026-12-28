# API Tester UI Review: MCP server

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server from [api-tester.com](https://api-tester.com/mcp/). It gives AI coding assistants a real headless browser, so they can look at a web page, find what is wrong and check their fix.

This repository holds setup instructions only. The server is a hosted service, and its source code is not public.

## Connect

**claude.ai (web and desktop):** Settings → Connectors → Add custom connector → enter `https://api-tester.com/mcp/http` → Connect, then sign in with your email. No key to paste.

**Claude Code:**
    claude mcp add --transport sse api-tester-ui https://api-tester.com/mcp/sse --header "x-api-key: at_your_key_here"

**Cursor** (`.cursor/mcp.json`) and other MCP clients:
    {
      "mcpServers": {
        "api-tester-ui": {
          "url": "https://api-tester.com/mcp/sse",
          "headers": { "x-api-key": "at_your_key_here" }
        }
      }
    }

Get a free key (100 sessions a month, no card) at https://api-tester.com/mcp/. Full instructions: https://api-tester.com/mcp/docs.html

## Tools (18)
- Capture: take_screenshot, take_responsive_screenshots
- Audit: audit_accessibility, get_performance_metrics, analyze_page_structure, analyze_seo, get_console_and_network, extract_design_tokens, full_ui_review
- Inspect: inspect_element, inspect_styles, analyze_storage, analyze_security, profile_memory, analyze_coverage
- Content: extract_content, extract_links
- Diagnose: diagnose_issue

All tools take a public URL. Requests to localhost and private networks are blocked.

## Pricing
Free: 100 sessions a month, every tool. Paid plans start at $2 a month. One session is one connection; tool calls inside it are unlimited. Details: https://api-tester.com/mcp/pricing.html

## Support
help@api-tester.com · [FAQ](https://api-tester.com/mcp/faq.html)
