---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://code.claude.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://code.claude.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Zero data retention

> Learn about Zero Data Retention (ZDR) for Claude Code, available to qualified accounts on Claude for Enterprise, including scope, disabled features, and how to request enablement.

Zero Data Retention (ZDR) for Claude Code is available to qualified accounts on Claude for Enterprise. When ZDR is enabled, prompts and model responses generated during Claude Code sessions are processed in real time and not stored by Anthropic after the response is returned, except where needed to comply with law or combat misuse.

> [!NOTE]
>
> ZDR is not included in the standard Claude for Enterprise plan and cannot be enabled from your admin settings. It is available to qualified accounts and requires separate enablement by Anthropic. If your organization requires ZDR, [contact sales](https://www.anthropic.com/contact-sales?utm_source=claude_code\&utm_medium=docs\&utm_content=zero_data_retention_request) or your Anthropic account team to confirm eligibility.

Claude for Enterprise organizations that have enabled HIPAA can bring local sessions in the Claude Code CLI and the Code tab in Claude Desktop under their Business Associate Agreement (BAA) without ZDR once the unified HIPAA configuration, or the earlier (local mode) one, is applied. See [Set up Claude Code for a HIPAA-ready organization](https://code.claude.com/docs/en/hipaa-setup.md). Organizations without the HIPAA configuration still need ZDR for BAA coverage of Claude Code. See the [Implementation Guide](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6\&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide) for a list of Eligible Services.

ZDR on Claude for Enterprise gives enterprise customers the ability to use Claude Code with zero data retention and access administrative capabilities:

* Cost controls per user
* [Analytics](https://code.claude.com/docs/en/analytics.md) dashboard
* [Server-managed settings](https://code.claude.com/docs/en/server-managed-settings.md)
* Audit logs

ZDR for Claude Code on Claude for Enterprise applies only to Anthropic's direct platform. For Claude deployments on Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry, refer to those platforms' data retention policies.

## ZDR scope

ZDR covers Claude Code inference on Claude for Enterprise.

> [!WARNING]
>
> ZDR is enabled on a per-organization basis. Each new organization requires ZDR to be enabled separately by your Anthropic account team. ZDR does not automatically apply to new organizations created under the same account. Contact your account team to enable ZDR for any new organizations.

### Route Claude Code traffic to your ZDR organization

ZDR applies to requests that authenticate into a ZDR-enabled organization. If a developer signs in to Claude Code with a personal account or with an API key from a different organization, those sessions are not covered. To require that developers' claude.ai logins belong to your ZDR organization, deploy the `forceLoginMethod` and `forceLoginOrgUUID` managed settings; see [Restrict login to your organization](https://code.claude.com/docs/en/authentication.md#restrict-login-to-your-organization), which also explains how these keys treat Claude Console logins.

### What ZDR covers

ZDR covers model inference calls made through Claude Code on Claude for Enterprise. When you use Claude Code in your terminal, the prompts you send and the responses Claude generates are not retained by Anthropic. This applies to every model available to your ZDR organization. Some models require data retention by default; see [Model availability under ZDR](#model-availability-under-zdr).

### What ZDR does not cover

ZDR does not extend to the following, even for organizations with ZDR enabled. Except where a row says otherwise, these features follow [standard data retention policies](https://code.claude.com/docs/en/data-usage.md#data-retention):

| Feature | Details |
| - | - |
| Chat on claude.ai | Chat conversations through the Claude for Enterprise web interface are not covered by ZDR. |
| Cowork | Cowork sessions are not covered by ZDR. |
| Artifacts | Artifacts in chat conversations and Cowork sessions are not covered by ZDR, and are kept until deleted unless your organization sets a retention period for them. This includes [Claude Docs](https://support.claude.com/en/articles/16923645-get-started-with-claude-docs) and [Claude Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets). Artifacts are not available in Claude Code with ZDR. |
| Claude in Chrome | The [Claude in Chrome](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls) browser extension is not covered by ZDR. It is [not available in Claude Code](https://code.claude.com/docs/en/chrome.md#chrome-availability-with-hipaa-or-zero-data-retention) with ZDR, but members can still use it outside Claude Code where your organization allows it. |
| Claude Code Analytics | Does not store prompts or model responses, but collects productivity metadata such as account emails and usage statistics. Contribution metrics are not available for ZDR organizations; the [analytics dashboard](https://code.claude.com/docs/en/analytics.md) shows usage metrics only. |
| User and seat management | Administrative data such as account emails and seat assignments is retained under standard policies. |
| Third-party integrations | Data processed by third-party tools, MCP servers, or other external integrations is not covered by ZDR. Review those services' data handling practices independently. |

## Features disabled under ZDR

When ZDR is enabled for a Claude Code organization on Claude for Enterprise, certain features that require storing prompts or completions are automatically disabled at the backend level:

| Feature | Reason |
| - | - |
| [Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web.md), including those started from the [Desktop app](https://code.claude.com/docs/en/desktop.md#cloud-sessions) | Requires server-side storage of session data, including conversation history with prompts and completions. |
| [Chat and Cowork unified](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization) | Requires cloud sessions. |
| [Claude Tag](https://claude.com/docs/claude-tag) | Retains channel memory and session transcripts. |
| [Artifacts](https://code.claude.com/docs/en/artifacts.md) in Claude Code, including [Claude Docs](https://support.claude.com/en/articles/16923645-get-started-with-claude-docs) and [Claude Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) | Requires storing their content on Anthropic-operated infrastructure. |
| Feedback submission (`/feedback`, `/bug`, `/share`) | Submitting feedback sends conversation data to Anthropic. |
| [Remote Control](https://code.claude.com/docs/en/remote-control.md) | Stores the session transcript on Anthropic servers to sync the conversation across devices. |

These features are blocked in the backend regardless of client-side display. If you see a disabled feature in the Claude Code terminal during startup, attempting to use it returns an error indicating the organization's policies do not allow that action.

Future features may also be disabled if they require storing prompts or completions.

### Model availability under ZDR

Claude Fable 5.2, Fable 5.1, and Fable 5 are [Covered Models](https://support.claude.com/en/articles/15425695-covered-models) that [require data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements) by default, and whether a ZDR organization or workspace can use them is governed by the Covered Models policies rather than by Claude Code. Where your organization can't use them, the models are either absent from the `/model` picker or shown as disabled, and the server rejects requests for them regardless of client configuration.

Claude Opus 5.6, the [default model](https://code.claude.com/docs/en/model-config.md#default-model-setting) on most plans, is also a Covered Model. It requires data retention unless Anthropic confirms that your organization is eligible to use it under ZDR for your own internal use and you accept any required terms. To check your eligibility, contact your Anthropic account team or see [Model-specific data retention requirements](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Other models remain available under ZDR.

#### Switch to a model available under ZDR

If you see `In order to access this model, your organization or workspace must have data retention enabled.`, run `/model claude-opus-5-5` to switch to Opus 5.5. If the message returns, change the model [where you set it](https://code.claude.com/docs/en/model-config.md#setting-your-model). To choose the Opus version for your organization, see [Control the model users run on](https://code.claude.com/docs/en/model-config.md#control-the-model-users-run-on).

## Data retention for policy violations

Even with ZDR enabled, Anthropic may retain data where required by law or to address Usage Policy violations. If a session is flagged for a policy violation, Anthropic may retain the associated inputs and outputs for up to 2 years, consistent with Anthropic's standard ZDR policy.

## Request ZDR

To request ZDR for Claude Code on Claude for Enterprise, [contact sales](https://www.anthropic.com/contact-sales?utm_source=claude_code\&utm_medium=docs\&utm_content=zero_data_retention_request) or your Anthropic account team. Your account team will submit the request internally, and Anthropic will review and enable ZDR on your organization after confirming eligibility. All enablement actions are audit-logged.

If you are currently using ZDR for Claude Code via pay-as-you-go API keys, you can transition to Claude for Enterprise to gain access to administrative features while maintaining ZDR for Claude Code. Contact your account team to coordinate the migration.
