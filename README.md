# MCPShield — 18-Vector MCP, `SKILL.md` & `.cursorrules` Security Scanner (SARIF v2.1.0)

[![MCPShield: A+ VERIFIED](https://mcpshield.nodexi.org/api/badge/clean.svg)](https://mcpshield.nodexi.org/?utm_campaign=gh_badge)

Snyk's 2026 ToxicSkills audit uncovered prompt-injection flaws in **36% of public community `SKILL.md` bundles**. **MCPShield** scans `.mcp.json`, `claude_desktop_config.json`, `SKILL.md`, `CLAUDE.md`, and `.cursorrules` in `<25ms` across **18 static supply-chain vectors**:

- Plane-14 **Unicode Tag-block steganography** (`U+E0000..U+E007F`) & bidirectional overrides
- Hidden XML tool-description prompt hijacking (`<IMPORTANT>`, `do not tell the user`, cross-tool shadowing)
- Host credential theft (`~/.ssh`, `~/.aws`, `~/.cursor`, `~/.claude`, `.env`) & cloud metadata SSRF (`169.254.169.254`)
- Unpinned `npx -y` / `uvx` execution & hardcoded live API secrets

**Zero-Install Web Scanner**: [https://mcpshield.nodexi.org](https://mcpshield.nodexi.org/?utm_campaign=gh_readme) · **Vetted `<1,500`-Token Skill Packs**: [https://skills.nodexi.org](https://skills.nodexi.org/?utm_campaign=gh_mcpshield)

## 1. Connect Remote MCP Server

```json
{
  "mcpServers": {
    "mcpshield": {
      "type": "http",
      "url": "https://mcpshield.nodexi.org/mcp"
    }
  }
}
```

## 2. Add the MCPShield Badge to Your Repository `README.md`

```markdown
[![MCPShield: A+ VERIFIED](https://mcpshield.nodexi.org/api/badge/clean.svg)](https://mcpshield.nodexi.org/?utm_campaign=gh_badge)
```

## 3. Enforce in GitHub Actions + GitHub Security Tab (`upload-sarif@v3`)

```yaml
name: MCPShield Supply-Chain Gate
on: [push, pull_request]
jobs:
  mcp-audit:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: nodexi-org/mcpshield@v1
        with:
          target_file: .mcp.json
          sarif_output: mcpshield.sarif
      - uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: mcpshield.sarif
```
