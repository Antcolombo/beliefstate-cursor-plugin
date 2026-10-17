# BeliefState for Cursor

Find stock research, compare investor theses, and trace what changed using dated
evidence, catalysts, risks, and invalidation conditions.

This plugin connects Cursor to the hosted BeliefState MCP service. It contains
configuration and an icon; research, authentication, and billing stay with
BeliefState.

## Setup

1. Create or sign in to your [BeliefState account](https://beliefstate.ai/connect).
2. Create a BeliefState API key in your account settings.
3. Configure `BELIEFSTATE_API_KEY` in Cursor's plugin settings. Never put the key
   in a prompt or commit it to Git.
4. Enable the BeliefState MCP server. Check available company coverage before
   requesting research.

Company coverage checks are free. Research requests use your account's research
allowance or prepaid credits. An API key is required.

## Example requests

- Compare the available bull and bear cases for a company and show the evidence.
- Trace how published investor views changed over a specified period.
- Explain a thesis's catalysts, risks, invalidation conditions, and coverage gaps.

Keep source publication dates separate from when BeliefState observed a source.
Published views, self-reported positions, and verified executions are different
evidence types. Missing coverage stays unknown. BeliefState does not place trades.

[MCP documentation](https://docs.beliefstate.ai/guides/mcp-server) ·
[Privacy](https://beliefstate.ai/privacy) · [Terms](https://beliefstate.ai/terms) ·
[Support](https://beliefstate.ai/contact)

The MIT license covers this package's configuration and documentation. Access to
the hosted service and research data follows the BeliefState terms linked above.
