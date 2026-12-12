# CLAUDE.md — hexstrike-ai

HexStrike AI: a cybersecurity automation platform exposing security tools over MCP.

## Layout
- `hexstrike_server.py` (~17.3k lines): Flask HTTP server. 54 classes, 156 routes.
  Key classes: IntelligentDecisionEngine, CVEIntelligenceManager, AIExploitGenerator,
  VulnerabilityCorrelator, CTFWorkflowManager, EnhancedCommandExecutor.
- `hexstrike_mcp.py` (~5.5k lines): MCP client/wrapper. 151 @mcp.tool wrappers that
  call the server's HTTP routes. Run with `--server http://<host>:8888`.
- `hexstrike-ai-mcp.json`: MCP registration. The IP is a placeholder — set a real one.

## Reality
- No test suite exists. Don't claim tests pass; there are none to run.
- Two files, both very large: grep/sed before reading whole files.
