# Anthropic Claude Data Usage Policy

## Key Data Training Changes

Beginning August 28, 2025, Anthropic is introducing opt-in model training for consumer accounts. As stated: "we're giving you the choice to allow your data to be used to improve future Claude models."

Consumer users (Free, Pro, Max) can now decide whether their conversations contribute to model development. The deadline for making this selection is October 8, 2025, though users may change preferences anytime in Privacy Settings.

## Data Retention Frameworks

**Consumer accounts** operate under two tiers:
- Users permitting data use: 5-year retention
- Users declining data use: 30-day retention

**Commercial accounts** (Team, Enterprise, API) maintain shorter retention:
- Standard: 30 days
- Zero data retention: Available via specific API key configuration
- Local caching: Up to 30 days for session resumption

## Commercial User Protections

Notably, "Anthropic does not train generative models using code or prompts sent to Claude Code under commercial terms, unless the customer has chosen" to participate in optional programs like the Developer Partner Program.

## Telemetry and Opt-Out Options

Claude Code implements three external services with encryption protections:
- **Statsig**: Operational metrics (disable via `DISABLE_TELEMETRY`)
- **Sentry**: Error logging (disable via `DISABLE_ERROR_REPORTING`)
- **Bug reporting**: Full conversation submission (disable via `DISABLE_BUG_COMMAND`)

Bedrock and Vertex API users have these services disabled by default, prioritizing privacy for enterprise deployments.
