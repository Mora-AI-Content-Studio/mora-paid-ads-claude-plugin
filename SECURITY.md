# Security policy

## Scope

This repository contains public connector configuration and workflow documentation. The hosted MCP runtime
and OAuth implementation are private Mora application code. Do not submit secrets, private runtime code,
database identifiers, or customer data here.

Repository: https://github.com/mora-marketer/mora-paid-ads-claude-plugin

## Safe use

- Install from Claude's plugin directory or this repository, and authenticate only through Mora's browser consent flow.
- Do not paste a Mora session token or OAuth token into source control, prompts, screenshots, issue reports,
  `.mcp.json`, or shared configuration.
- Mora uses OAuth 2.1 authorization code, public CIMD client identity, and PKCE S256. There is no public API-key
  program and no Dynamic Client Registration endpoint.
- This plugin connects to `https://app.mora-marketer.com/api/mcp/paid-ads`. Mora's server asks for `mora.read`
  when a client connects. Mora's sign-in page then shows every permission Mora has as its own line, whatever the
  app asked for: ad reporting is ticked by default and every write permission is unticked. A connection reaches
  only the workspaces the person ticks (an account with one workspace gets that one). This plugin's tools use:
  - `mora.read`: listing the workspaces, store revenue by channel, and the public-page tracking check
  - `mora.read.ads`: ad-account reporting ("Also read ad reporting", ticked by default)
  - `mora.write.feedback`: telling Mora's team an answer looked wrong ("Report answers that look wrong", unticked by
    default)
  - `mora.propose.ad_changes`: proposing to stop a campaign or switch off an ad ("Propose stopping campaigns and
    switching off ads", unticked by default). A proposal changes nothing until a workspace owner or admin approves it
    in Mora.
- A tool whose permission was not granted answers with a 403 that asks for it; nothing runs until the person approves
  it on Mora's sign-in page.
- No tool in this plugin changes an ad account by itself, spends money, saves a draft or publishes anything. The only
  change it can ask for, stopping a campaign or switching off an ad, waits for a workspace owner or admin in Mora.
- The plugin runs no code on the user's machine and reaches only `app.mora-marketer.com`.
- Treat tool output as private account data and do not forward it to another service without the account
  owner's direction.

## Reporting a vulnerability

For credential exposure, tenant-isolation, OAuth, or hosted-runtime issues, contact `security@mora-marketer.com`
with the affected endpoint, reproduction steps, timestamps, and redacted evidence. Do not open a public issue
for an active credential or a suspected cross-account data disclosure.

For connector-only bugs, open a GitHub issue after removing tokens and private account data.
