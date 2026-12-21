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

# Claude Code on Google Cloud's Agent Platform

> Learn about configuring Claude Code through Google Cloud's Agent Platform, formerly Vertex AI, including setup, IAM configuration, and troubleshooting.

**Deploying Claude Code across your organization?** Talk to sales about enterprise plans, SSO, and centralized billing.

View plans
Contact sales

This page covers one of the two ways to use Claude through your Google Cloud project: Google Cloud's Agent Platform, formerly Vertex AI, which Google manages.

> [!NOTE]
>
> If you use Claude Models on Google Cloud (Anthropic managed), or you use Agent Platform in the **Code** tab of the Claude Desktop app, you need different setup steps:
>
> * **Claude Models on Google Cloud (Anthropic managed)**: follow [its Claude Code setup page](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed.md)
> * **Code tab, when your organization installed the Claude Desktop app**: ask your administrator to [configure the app for Agent Platform](https://claude.com/docs/third-party/claude-desktop/vertex)
> * **Code tab, when you install the Claude Desktop app yourself**: follow the [single-machine setup steps](https://claude.com/docs/third-party/claude-desktop/installation#single-machine-setup) and enter the [connection and model values for Agent Platform](https://claude.com/docs/third-party/claude-desktop/vertex#configure-the-app)
>
> To check which of the two Google Cloud offerings you use, see [Which offering are you using?](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/overview#which-offering-are-you-using)

## Prerequisites

Before configuring Claude Code with Google Cloud's Agent Platform, formerly Vertex AI, ensure you have:

* A Google Cloud Platform (GCP) account with billing enabled
* A GCP project with Google Cloud's Agent Platform API enabled
* Access to desired Claude models (for example, Claude Sonnet 4.6)
* Google Cloud SDK (`gcloud`) installed and configured
* Quota allocated in desired GCP region

To sign in with your own Google Cloud's Agent Platform credentials, follow [Sign in with Google Cloud's Agent Platform](#sign-in-with-agent-platform) below. To deploy Claude Code across a team, use the [manual setup](#set-up-manually) steps and [pin your model versions](#5-pin-model-versions) before rolling out.

## Sign in with Agent Platform

If you have Google Cloud credentials and want to start using Claude Code through Google Cloud's Agent Platform, the login wizard walks you through it. You complete the GCP-side prerequisites once per project; the wizard handles the Claude Code side.

**1. Enable Claude models in your GCP project**

[Enable Google Cloud's Agent Platform API](#1-enable-agent-platform-api) for your project, then request access to the Claude models you want in the [Google Cloud's Agent Platform Model Garden](https://console.cloud.google.com/vertex-ai/model-garden). See [IAM configuration](#iam-configuration) for the permissions your account needs.

**2. Start Claude Code and choose Google Cloud's Agent Platform**

Run `claude`. At the login prompt, select **3rd-party platform**, then **Google Vertex AI**, the label the login prompt still uses for Google Cloud's Agent Platform. If you're already signed in, run `/login` to open the same menu.

**3. Follow the wizard prompts**

Choose how you authenticate to Google Cloud: Application Default Credentials from `gcloud`, a service account key file, or credentials already in your environment. The wizard asks for your project and region, verifies which Claude models your project can invoke, and lets you pin them. It saves the result to the `env` block of your [user settings file](https://code.claude.com/docs/en/settings.md), so you don't need to export environment variables yourself.

After you've signed in, run `/setup-vertex` any time to reopen the wizard and change your credentials, project, region, or model pins. The model pin step starts from your currently pinned models. The wizard writes to `~/.claude/settings.json`, or to `$CLAUDE_CONFIG_DIR/settings.json` when [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars#variables) is set.

## Region configuration

Claude Code supports Google Cloud's Agent Platform [global](https://cloud.google.com/blog/products/ai-machine-learning/global-endpoint-for-claude-models-generally-available-on-vertex-ai), multi-region, and regional endpoints. Set `CLOUD_ML_REGION` to `global`, a multi-region location such as `eu` or `us`, or a specific region such as `us-east5`. Claude Code selects the correct Google Cloud's Agent Platform hostname for each form, including the `aiplatform.eu.rep.googleapis.com` and `aiplatform.us.rep.googleapis.com` hosts for multi-region locations.

> [!NOTE]
>
> Model availability varies across [specific regions](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/locations#genai-partner-models), multi-region locations, and [global endpoints](https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-partner-models#supported_models). You may need to switch to a supported location or specify a supported model.

## Set up manually

To configure Google Cloud's Agent Platform through environment variables instead of the wizard, for example in CI or a scripted enterprise rollout, follow the steps below.

### 1. Enable Agent Platform API

Enable Google Cloud's Agent Platform API in your GCP project. Replace `YOUR-PROJECT-ID` with your GCP project ID here and in the configuration step below:

```bash theme={null}
# Set your project ID
gcloud config set project YOUR-PROJECT-ID

# Enable Agent Platform API
gcloud services enable aiplatform.googleapis.com
```

### 2. Request model access

Request access to Claude models in Google Cloud's Agent Platform:

1. Go to the [Google Cloud's Agent Platform Model Garden](https://console.cloud.google.com/vertex-ai/model-garden)
2. Search for "Claude" models
3. Request access to desired Claude models (for example, Claude Sonnet 4.6)
4. Wait for approval (may take 24-48 hours)

#### Data sharing on Agent Platform

Claude Opus 5.6, the default Opus model, is a [Covered Model](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements). Unless Anthropic or Google has confirmed that your project can use it with zero data retention, you must share its prompts and responses with Anthropic. Shared prompts and responses are retained for at least 30 days.

If your project isn't confirmed, Agent Platform rejects requests to this model until you turn on data sharing, with a 403 error that says it `requires data sharing`.

You can resolve the error in the following ways:

* **Switch to Claude Opus 5.5**: if you need zero data retention, [set your model](https://code.claude.com/docs/en/model-config.md#setting-your-model) to `claude-opus-5-5`. Keep it there until your Google Cloud or Anthropic account team confirms that your project can use Claude Opus 5.6 with zero data retention.
* **Turn on data sharing**: open the Claude Opus 5.6 page from [Anthropic's Claude on Google Cloud models](https://docs.cloud.google.com/gemini/platform/models/partner-models/claude) and follow its data sharing step for each location you use.

### 3. Configure GCP credentials

Claude Code uses standard [Google Cloud authentication](https://cloud.google.com/docs/authentication).

Claude Code supports [X.509 certificate-based Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation-with-x509-certificates) through the same Application Default Credentials chain. Set `GOOGLE_APPLICATION_CREDENTIALS` to the path of your credential configuration file.

> [!NOTE]
>
> Claude Code addresses Google Cloud's Agent Platform requests to the project in `ANTHROPIC_VERTEX_PROJECT_ID`, even when `GCLOUD_PROJECT`, `GOOGLE_CLOUD_PROJECT`, or the credential file referenced by `GOOGLE_APPLICATION_CREDENTIALS` carries a different project.

#### Advanced credential configuration

Claude Code supports automatic credential refresh for GCP through the `gcpAuthRefresh` setting. Add it to your Claude Code [settings file](https://code.claude.com/docs/en/settings.md), for example `~/.claude/settings.json`. When Claude Code detects that your GCP credentials are expired or cannot be loaded, it runs the configured command to obtain new credentials before retrying the request.

```json theme={null}
{
  "gcpAuthRefresh": "gcloud auth application-default login",
  "env": {
    "ANTHROPIC_VERTEX_PROJECT_ID": "your-project-id"
  }
}
```

Before running the command, Claude Code requests an access token with your current credentials to confirm they're actually expired, and skips the command when they still work.

If the check doesn't finish within five seconds, Claude Code also skips the command and runs it only after a request fails with a credential error.

Claude Code shows you the command's output, but can't send the command interactive input. This works well for browser-based authentication flows where the CLI shows a URL and you complete authentication in the browser. The refresh command times out after three minutes if authentication does not complete. If you set `gcpAuthRefresh` in project settings such as `.claude/settings.json`, Claude Code runs it under the same [workspace trust rule as hooks in settings files](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder), which includes `-p` sessions in folders you've never trusted.

### 4. Configure Claude Code

Set the following environment variables:

```bash theme={null}
# Enable Agent Platform integration
export CLAUDE_CODE_USE_VERTEX=1
export CLOUD_ML_REGION=global
export ANTHROPIC_VERTEX_PROJECT_ID=YOUR-PROJECT-ID

# Optional: Override the Agent Platform endpoint URL for custom endpoints or gateways
# export ANTHROPIC_VERTEX_BASE_URL=https://aiplatform.googleapis.com/v1

# When CLOUD_ML_REGION=global, override region for models that don't support global endpoints
# export VERTEX_REGION_CLAUDE_HAIKU_4_5=us-east5
# export VERTEX_REGION_CLAUDE_4_6_SONNET=europe-west1
```

Most model versions have a corresponding `VERTEX_REGION_CLAUDE_*` variable, listed in the [environment variables reference](https://code.claude.com/docs/en/env-vars.md#variables). Check [Google Cloud's Agent Platform Model Garden](https://console.cloud.google.com/vertex-ai/model-garden) to determine which models support global endpoints versus regional only.

If a region value isn't shaped like a region or location name, such as a value with a slash, dot, or space, Claude Code treats it as unset. Each variable then falls back to a different source:

* `VERTEX_REGION_CLAUDE_*`: falls back to the variable that its [reference row](https://code.claude.com/docs/en/env-vars.md#variables) names, if any, then to `CLOUD_ML_REGION`
* `CLOUD_ML_REGION`: falls back to `us-east5`

[Prompt caching](https://code.claude.com/docs/en/prompt-caching.md) is enabled automatically. To disable it, set `DISABLE_PROMPT_CACHING=1`. To request a 1-hour cache TTL instead of the 5-minute default, set `ENABLE_PROMPT_CACHING_1H=1`; cache writes with a 1-hour TTL are billed at a higher rate. To set different TTLs for your main conversation and for the requests Claude Code makes outside it, [choose the TTL yourself](https://code.claude.com/docs/en/prompt-caching.md#choose-the-ttl-yourself).

To raise your rate limits, contact Google Cloud support. When using Google Cloud's Agent Platform, the `/logout` command is unavailable since authentication is handled through Google Cloud credentials.

Claude Code decides between [MCP tool search](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search) and upfront loading by model generation:

* **Claude Opus 4.5, Sonnet 4.5, Haiku 4.5, and later**: Claude Code enables tool search by default.
* **Earlier models**: Claude Code loads MCP tool definitions upfront, because their Agent Platform serving stacks reject the required beta header. Setting `ENABLE_TOOL_SEARCH=true` doesn't override this.

### 5. Pin model versions

> [!WARNING]
>
> Pin specific model versions when deploying to multiple users. Without pinning, model aliases such as `sonnet` and `opus` resolve to Claude Code's built-in default for Google Cloud's Agent Platform, which can lag the newest release and may not yet be enabled in your project. Claude Code [falls back](#startup-model-checks) to an earlier or lower-tier model at startup when the default is unavailable, but pinning lets you control when your users move to a new model.

To pin a model version, set the `ANTHROPIC_DEFAULT_*_MODEL` environment variables to specific Agent Platform model IDs.

For each alias's default version on Google Cloud's Agent Platform, see [Model aliases](https://code.claude.com/docs/en/model-config.md#model-aliases). To use Haiku 5.5, run `claude --model claude-haiku-5-5` from your shell on v2.1.293 or later.

This example pins each alias to a specific version:

```bash theme={null}
export ANTHROPIC_DEFAULT_OPUS_MODEL='claude-opus-4-8'
export ANTHROPIC_DEFAULT_SONNET_MODEL='claude-sonnet-5'
export ANTHROPIC_DEFAULT_HAIKU_MODEL='claude-haiku-4-5@20251001'
```

For current and legacy model IDs, see [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview). See [Model configuration](https://code.claude.com/docs/en/model-config.md#pin-models-for-third-party-deployments) for the full list of environment variables.

After you pin, you can also [hide older versions from the `/model` picker](https://code.claude.com/docs/en/model-config#model-picker-with-a-pinned-model).

Claude Code uses these default models when no pinning variables are set:

| Model type | Default value |
| :- | :- |
| Primary model | `claude-opus-5-6` |
| Small/fast model | `claude-sonnet-5-6` |

Before v2.1.332, the `sonnet` alias and the small/fast model on Google Cloud's Agent Platform were Sonnet 4.5.

Background tasks such as session title generation use the small/fast model, normally a Haiku-class model. On Google Cloud's Agent Platform, Claude Code uses the default Sonnet model for background tasks because Haiku may not be enabled in every project or region. Two selections change which model carries them:

* When you select a primary model with `--model`, `ANTHROPIC_MODEL`, or the `model` setting, background tasks use that model. When Claude Code starts the session on the model you set with [`ANTHROPIC_DEFAULT_MODEL`](https://code.claude.com/docs/en/model-config#set-a-default-model-for-new-sessions), background tasks use that model too. Setting `ANTHROPIC_DEFAULT_OPUS_MODEL` without `ANTHROPIC_DEFAULT_SONNET_MODEL` also counts as a selection, because the built-in Sonnet model may not be enabled in a project that steers its own Opus.
* To use Haiku for background tasks, set `ANTHROPIC_DEFAULT_HAIKU_MODEL` to a model ID that is available in your project.

> [!WARNING]
>
> Opus models have a higher per-token price than Sonnet models, so if you don't pin a primary model, you're billed at the Opus rate. To use Sonnet 5 as the primary model, set `ANTHROPIC_MODEL` to its full model ID. A deployment that steers the default with `ANTHROPIC_DEFAULT_SONNET_MODEL` and doesn't set `ANTHROPIC_DEFAULT_OPUS_MODEL` keeps its steered Sonnet model as the default, unless [`enforceAvailableModels`](https://code.claude.com/docs/en/model-config#enforce-the-allowlist-for-the-default-model) is on.

To customize models further:

```bash theme={null}
export ANTHROPIC_MODEL='claude-opus-4-8'
export ANTHROPIC_DEFAULT_HAIKU_MODEL='claude-haiku-4-5@20251001'
```

### 6. Verify your configuration

Start Claude Code and run `/status` to confirm the setup. The `API provider` line shows `Google Vertex AI`, and the `GCP project`, `Default region`, and `Model` lines show your project ID, region, and resolved model. If the provider line is missing, the environment variables aren't reaching the process. Confirm they are exported in the shell where you launched `claude`, or set them in the `env` block of your [settings file](https://code.claude.com/docs/en/settings.md).

## Startup model checks

At startup, Claude Code checks that your project can use the models it plans to run. The result depends on whether you [pinned a model version](#5-pin-model-versions):

* **You pinned an older model version**: if your project can invoke the newer version, Claude Code prompts you to update the pin. If you accept, Claude Code writes the new model ID to your [user settings file](https://code.claude.com/docs/en/settings.md) and restarts.
* **You didn't pin, and the default model isn't available**: Claude Code shows a notice and uses an earlier model version for that session, or a Sonnet model if no Opus version is available. To stop the notice, enable the model that it names or pin a version of that model.
* **You didn't pin, and you have no quota for the default model**: requests can fail until you raise the quota or [pin a model version](#5-pin-model-versions).

Claude Code doesn't prompt you to update these pins:

* A pin in the `env` block of [managed settings](https://code.claude.com/docs/en/managed-settings.md)
* On v2.1.354 or later, a pin in the `env` block of project settings, local settings, or settings that you pass with `--settings`
* On v2.1.354 or later, a pin whose [`VERTEX_REGION_CLAUDE_*` variable](#4-configure-claude-code) names a region other than `global`, your default region, or the newer version's region

### Start a session on a specific model

If you [start a session](https://code.claude.com/docs/en/model-config.md#setting-your-model) on a specific Sonnet or Opus version, such as with `--model`, Claude Code pins the matching alias to that version for the session. It also skips the startup check for the default that your model replaces. An alias that you already pinned keeps its version.

When you start a session on a model alias such as `opus` or on a model ID Claude Code doesn't recognize, that value doesn't act as a pin.

### Remembered model refusals

When the startup model checks find a model your project can't invoke, Claude Code can remember the refusal on this machine for up to a day. If your administrator re-enables a current default model, start Claude Code at least ten minutes after the last check to use the model again. To stop Claude Code from remembering refusals, set [`CLAUDE_CODE_SKIP_MODEL_ACCESS_MEMORY=1`](https://code.claude.com/docs/en/env-vars).

### When your organization enforces a model allowlist

To limit the startup model checks and their [fallback](#startup-model-checks) to models your `availableModels` list permits, set [`enforceAvailableModels`](https://code.claude.com/docs/en/model-config#enforce-the-allowlist-for-the-default-model) in managed settings. This requires Claude Code v2.1.287 or later.

The checks compare each entry with the model ID they would send to Agent Platform, so write the list in those IDs.

This example permits Opus 4.8 and Sonnet 4.6:

```json theme={null}
{
  "availableModels": ["claude-opus-4-8", "claude-sonnet-4-6"],
  "enforceAvailableModels": true
}
```

For aliases, version prefixes, and `modelOverrides` entries, see [Pin models for third-party deployments](https://code.claude.com/docs/en/model-config.md#pin-models-for-third-party-deployments).

### When a model is disabled mid-session

When Agent Platform rejects your session's model as unavailable in your project or region, Claude Code switches your session to another model, and you can keep working. You see a message that starts with `Switched to <fallback> because <model> is not available`. This happens, for example, when an administrator disables the model in [Model Garden](https://console.cloud.google.com/vertex-ai/model-garden) or it isn't served in your region.

If you configured a [fallback model chain](https://code.claude.com/docs/en/model-config.md#fallback-model-chains), Claude Code switches to your configured fallback instead. Without a chain, the request fails in cases such as these:

* Your session is on a [pinned model](#5-pin-model-versions)
* Your session is still on the [specific Sonnet or Opus version you started it on](#start-a-session-on-a-specific-model), such as with the `--model` flag
* In this session, you last set `/model` to a specific [non-default](#5-pin-model-versions) Sonnet or Opus version, such as Opus 4.8
* None of the [models Claude Code tries](#startup-model-checks) is available. In [auto mode](https://code.claude.com/docs/en/permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry), Claude Code only switches to a model auto mode supports on Agent Platform.

If the request fails because the model is unavailable, run [`/model`](https://code.claude.com/docs/en/model-config#setting-your-model), highlight a model available in your project and region, and press `s` to switch this session.

To have rejected requests fail instead of switching, set [`CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK=1`](https://code.claude.com/docs/en/env-vars). If you configured a fallback model chain, remove it as well, because Claude Code still moves to that fallback.

## IAM configuration

Assign the `roles/aiplatform.user` role, which includes the required permissions:

* `aiplatform.endpoints.predict` - Required for model invocation and token counting

For more restrictive permissions, create a custom role with only the permissions above.

For details, see [Google Cloud's Agent Platform IAM documentation](https://cloud.google.com/vertex-ai/docs/general/access-control).

## 1M token context window

These models run with the [1M token context window](https://platform.claude.com/docs/en/build-with-claude/context-windows#context-window-sizes-by-model) by default on Google Cloud's Agent Platform, with no `[1m]` suffix needed:

* Fable models
* Sonnet 5 and later
* Haiku 5.5
* Opus 4.7 and later

To keep a 200K window instead, set [`CLAUDE_CODE_DISABLE_1M_CONTEXT=1`](https://code.claude.com/docs/en/model-config#turn-off-1m-context).

Opus 4.6 and Sonnet 4.6 reach the 1M window when you select their `[1m]` variant. The [setup wizard](#sign-in-with-agent-platform) offers a 1M context option when it pins either model. To enable it for a manually pinned model instead, append `[1m]` to the model ID. See [Pin models for third-party deployments](https://code.claude.com/docs/en/model-config.md#pin-models-for-third-party-deployments) for details, including how to use the 1M window without changing the pin.

Before v2.1.287, the Fable models and Opus 4.7 and later ran with a 200K window by default on Google Cloud's Agent Platform and reached the 1M window through a `[1m]` suffix.

## Troubleshooting

If you encounter "Could not load the default credentials" errors:

* Run `gcloud auth application-default login` to set up Application Default Credentials
* Set `GOOGLE_APPLICATION_CREDENTIALS` to a service account key file path
* See [Configure GCP credentials](#3-configure-gcp-credentials) for all options

If you encounter quota issues:

* Check current quotas or request quota increase through [Cloud Console](https://cloud.google.com/docs/quotas/view-manage)

If you encounter "model not found" 404 errors:

* Confirm model is Enabled in [Model Garden](https://console.cloud.google.com/vertex-ai/model-garden)
* Verify the model is available in the location you specified. Some models are offered only on `global` or multi-region locations such as `eu` and `us`, not in specific regions
* If using `CLOUD_ML_REGION=global`, check that your models support global endpoints in [Model Garden](https://console.cloud.google.com/vertex-ai/model-garden) under "Supported features". For models that don't support global endpoints, either:
  * Specify a supported model via `ANTHROPIC_MODEL` or `ANTHROPIC_DEFAULT_HAIKU_MODEL`, or
  * Set a region or multi-region location using the model's `VERTEX_REGION_CLAUDE_*` variable, listed in the [environment variables reference](https://code.claude.com/docs/en/env-vars.md#variables)

If you encounter 429 errors:

* For regional endpoints, ensure the primary model and small/fast model are supported in your selected region
* Consider switching to `CLOUD_ML_REGION=global` for better availability

## Additional resources

* [Google Cloud's Agent Platform documentation](https://cloud.google.com/vertex-ai/docs)
* [Google Cloud's Agent Platform pricing](https://cloud.google.com/vertex-ai/pricing)
* [Google Cloud's Agent Platform quotas and limits](https://cloud.google.com/vertex-ai/docs/quotas)
