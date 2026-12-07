# Contributing

Contributions to this repository must stay within the public connector and workflow boundary. Do not add
private Mora runtime code, database queries, credentials, API keys, or claims that are not present in the
published server card or public documentation.

Repository: https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin

## Documentation changes

1. Check the published server card and OAuth metadata.
2. Name only the 15 tools that `https://app.mora-marketer.com/api/mcp?profile=paid` lists. A tool that profile does
   not list cannot be called through it, so a skill or agent that names one breaks. Mora maintainers run a check
   from Mora's product repository that fails when a file here names any other Mora tool.
3. Keep the scope boundary explicit: the sign-in asks for `mora.read`, and ad reporting (`mora.read.ads`) is a separate line, ticked by default, that every tool needs except `list_workspaces`, `check_site_tracking` and `get_revenue_attribution`. `send_mora_feedback` needs `mora.write.feedback`. Do not describe any other write.
4. Keep the safety boundary explicit: every tool reads, money is reported per channel and per currency, and nothing
   in an ad account is changed from Claude.
5. The Claude directory accepts only text files and the icon here: Markdown, JSON and YAML. No scripts.
6. Explain client compatibility claims with a tested client and date.

## Pull requests

Describe whether the change affects connector installation, workflow behavior, or only documentation. Never
include access tokens, customer payloads, or unredacted OAuth URLs with authorization codes.
