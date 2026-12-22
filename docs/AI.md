# AI at Shuffle

With AI becoming increasingly cheap and useful, Shuffle provides an AI framework built from the ground up to be controllable and transparent. Whether you are generating workflows, [running investigations](https://shuffle.security/incidents), or connecting your private tools to ChatGPT and Claude via the Model Context Protocol (MCP), Shuffle gives you full control over your models, prompts, data residency, and execution boundaries.

To connect ChatGPT, Claude or Cursor to every app in Shuffle with one URL, see [Model Context Protocol (MCP) & External Clients](#model-context-protocol-mcp--external-clients).

<!-- component:mcp-setup -->

Shuffle's AI buildout is primarily based on LLMs, and all LLM-related functionality passes through the [RunAiQuery() function, which you can look into here](https://github.com/Shuffle/shuffle-shared/blob/45a3e0a0018b767e9591d2f916ee004288bbd4a7/ai.go#L15631).

---

## AI, LLMs and Agents

These two subjects are often spoken about interchangeably, but the reality is that they differ by quite a bit. Short breakdown:

- **AI**: General term for all artificial intelligence. LLM is just a part of this. 
- **LLMs**: They generate text to answer you based on your input. That is it. 
- **Agents**: When asked, LLMs return decisions to perform, which the agent in turn performs, one after another, until your goal is achieved.

## Using LLMs

Shuffle offers a unified interface for language models across cloud, hybrid, and fully air-gapped environments. You can leverage managed AI credits out of the box or connect to your own models with zero container restarts.

<!-- component:shuffle-ai -->

### Cloud & Managed Credits

In Shuffle Cloud, LLM interactions, Agent reasoning loops, and workflow AI actions are powered by built-in **Shuffle AI credits**.
- **Regional Routing & Data Residency**: AI requests are dynamically routed to Google Cloud Platform (Vertex AI / Gemini) endpoints within your deployment's geographic region based on `SHUFFLE_GCE_LOCATION` (e.g. EU or US regional boundaries). This ensures full compliance with strict data residency requirements.
- **Quota & Credit Tracking**: tenant admins can view credit usage, remaining limits, and active allocations directly within the Shuffle AI drawer.
- **Programmatic LLM Access**: You can query your cloud model programmatically via Shuffle's OpenAI-compatible chat completions interface at [`POST /api/v1/chat/completions`](/docs/API#chat-completions).

### Using LLMs on-premises

For on-premises and private cloud installations, Shuffle provides two distinct architectural deployment models depending on whether you choose to run local GPU infrastructure:

1. **Option A: Cloud Sync (Zero-GPU Infrastructure)**
   - If you do not wish to provision or maintain local GPU hardware, you can leverage Shuffle AI credits from your on-premises instance.
   - **Prerequisite**: Navigate to **`/admin` -> Cloud Sync** and enter your Shuffler.io API key.
   - Once configured, on-prem Shuffle automatically falls back to routing inference requests outbound over HTTPS to `https://shuffler.io/api/v1`.
   - **Data Privacy**: Your playbooks, credentials, and app actions execute **100% locally** on your on-premises Orborus workers. Only the prompt and contextual text required for inference are forwarded to Shuffle Cloud's regional endpoints.

2. **Option B: Air-Gapped Local Model (100% Isolated)**
   - For high-security, defense, or air-gapped networks where zero data may leave your internal perimeter, connect Shuffle directly to a self-hosted inference server (such as Ollama, vLLM, LM Studio, or an enterprise LLM gateway).
   - No external requests are made; all tokens and telemetry remain strictly inside your network.

### How choosing a local LLM works

Shuffle enables tenants to configure or switch their active LLM provider directly through the user interface without editing configuration files or restarting backend containers:

1. **Open the Provider Selector**: Click the active provider chip (e.g. **Shuffle AI** or the configured model badge) in the top bar of [`/agents`](/agents) or click the interactive button above.
2. **Select a Provider Preset**: The right-hand sidebar opens with curated presets for:
   - **Local Inference**: Ollama (`http://localhost:11434/v1`), LM Studio (`http://localhost:1234/v1`), or Custom OpenAI-compatible endpoints.
   - **Cloud Providers**: Google Gemini, OpenAI, Anthropic, Mistral, Groq, DeepSeek, Together AI, or OpenRouter.
3. **Configure Endpoints & Credentials**:
   - **URL**: Enter the base URL of your API (e.g. `http://localhost:11434/v1` for local Ollama, or your internal reverse proxy URL).
   - **Model Name**: Select from the recommended model dropdown (e.g. `llama3.3`, `qwen3`, `deepseek-r1`) or type a custom model identifier.
   - **API Key**: Enter your provider API token (leave blank or enter a placeholder for unauthenticated local servers).
4. **Test Connection & Save**:
   - Click **Test Connection** to send a real-time health-check prompt. The sidebar displays latency and connectivity status.
   - Click **Save**. The configuration is securely stored in your tenant's App Authentication.
   - All subsequent agent runs, workflow AI nodes, and Ask AI queries across your tenants immediately route to the new model in real time.


<img width="1916" height="1338" alt="Using and testing a local LLM" src="https://github.com/user-attachments/assets/1f0bd6e1-f477-4039-9f97-179638ee4a76" />

---

## AI Agents

Agents in Shuffle are autonomous, goal-oriented systems that interact with the world using tools (playbooks, MCP apps, and custom scripts) to achieve specific operational outcomes.

<!-- component:agent-ui placeholder="Analyze an alert or investigate an IP..." -->

### What the buttons do on /agents

When you open [`/agents`](/agents) (or open an agent drawer on an alert or incident), you get a prompt box with a few buttons around it. Here is what they actually do:

| Button | Where it is | What it does | Example |
|---|---|---|---|
| Skill | Floating chip above the prompt | Loads a pre-tuned system prompt and locks in the right tools for a discipline (like incident triage). | Pick `Incident Handler` to triage an observable with `shuffle_incidents`. |
| Tools | Bottom toolbar (`+ Tools` & chips) | Picks which apps the agent can call. Stops it from calling tools you do not want it to touch. | Pick `virustotal` and `jira` so it can only look up IPs and open tickets. |
| LLM | Bottom toolbar (provider name) | Switches between Shuffle AI cloud credits, your own API key, or a local model (Ollama / LM Studio). | Switch to on-prem Ollama `llama3.3` if alert data cannot leave your network. |
| Attachments | Paperclip | Attach up to 3 images or screenshots for vision models. | Paste an alert screenshot or network map to extract IOCs. |
| Schedule | Calendar button | Runs the prompt on a recurring cron, or auto-detects a schedule from your text. | Type `check threat feed every day at 8am` and click Save schedule. |
| Run / Stop | Right-hand button | Starts the run, or stops an agent mid-way through if it is going down the wrong path. | Stop an agent if it starts investigating an irrelevant IP. |

<img width="720" height="856" alt="Using skills with Shuffle agents" src="https://github.com/user-attachments/assets/808c48f4-65da-4b49-b842-227f32232162" />

#### Skills
Pick a discipline. For now the skill picker on [`/agents`](/agents) shows three skills, all in beta: **Build Workflow**, **Incident Handler** and **Vulnerability Agent**. More skills are coming soon. Older skill names, such as `incident-response` and `build-workflows`, still work as aliases (see [Predefined Agent Skills](#predefined-agent-skills)):
* It gives the agent a focused system prompt instead of a generic chat prompt.
* It automatically locks in required apps (like `shuffle_incidents` for incident response) so they cannot be removed by accident.
* It fills in a clean starter prompt for that task.

#### Tools
By default, the agent only gets the tools you attach to the prompt. This keeps context small, saves tokens, and stops the model from calling things you did not want it to touch (like firing off Slack messages or updating tickets when you only asked it to check VirusTotal).

* **Add tools**: Click `+ Tools` to pick any app in your catalog.
* **Credentials**: If an app needs an API key, the chip will show a warning. Click it to set up credentials in the side drawer without losing what you typed.
* **Add a new tool on the spot**: If you need an API that is not in Shuffle yet, hit **Add App** and paste the documentation URL. Shuffle builds the OpenAPI spec and MCP tool on the spot in about 15 seconds (see [Adding new MCP tools](#adding-new-mcp-tools-and-generating-them-on-the-fly)).
* **Remove tools**: Hover over any tool chip and click the remove mark.
* **Approvals**: Picking a tool pre-approves it: the agent can read and change data in that app without asking. Deletes and workflow runs still ask. Once you pick tools, the agent can only use those apps. With no tools picked, it can use any app in your catalog, and asks first (see [Approvals](#approvals)).

#### LLM
You can switch the model running your agent at any time:
* **Shuffle AI Cloud**: Uses built-in cloud credits (Gemini Flash and Claude). Ready out of the box with nothing to configure.
* **Local & on-prem models**: Point the agent to an internal Ollama (`http://localhost:11434/v1`) or LM Studio instance. Essential if alert data or customer PII cannot leave your network.
* **Bring your own keys**: Plug in your own API key for OpenAI, Anthropic, Mistral, Groq, or DeepSeek.
* **Test connection**: Click the test button in the LLM drawer to check latency and make sure the model is actually responding before you kick off a run.

#### Attachments
Click the paperclip, drag and drop files into the prompt box, or paste a screenshot from your clipboard (up to 3 images):
* Passed as base64 into vision-capable models (like Gemini Flash or Claude).
* Handy for pasting an EDR window with an obfuscated PowerShell command, a network diagram, or an alert table from another tool to have the agent pull out the IOCs.

#### Schedule
If you want an agent prompt to run repeatedly instead of just once (like checking a threat feed every morning or cleaning up stale tickets every hour):

* **Auto-detected schedule**: If you type something like `run every 15 minutes` or `check threat feed every day at 8am`, Shuffle spots the schedule in your text, highlights the schedule button, and pre-fills the cron for you.
* **Presets or custom cron**: Click the schedule button to pick a preset (`Every 15 min`, `Hourly`, `Daily 9am`, `Weekdays 9am`, etc.) or write your own cron expression (`0 9 * * 1-5`).
* **What happens under the hood**: When you click **Save schedule**, Shuffle builds a real background workflow (`workflow_type: "AGENT_SCHEDULE"`) with a Schedule trigger wired directly into an AI Agent node with your prompt, LLM, and tools, and registers it with the scheduler engine.
* **Managing your schedules**: On the [`/agents`](/agents) page, open the workflow dropdown in the activity feed. Pick your scheduled workflow to see past runs, click **Edit** to tweak the prompt or tools, or click **Stop** to turn it off.

### How an Agent works under the hood

When you run an agent in Shuffle (from [`/agents`](/agents), inside a workflow node, or via the API), it executes an autonomous decision loop implemented in Shuffle's [open source execution engine (HandleAiAgentExecutionStart)](https://github.com/Shuffle/shuffle-shared/blob/b025888532cdc1b621ff78d9c5d417b0121582e9/ai.go#L8340).

1. **Tool Discovery**: The agent doesn't get the full schema of every tool up front. It searches the action catalog (`get_search_actions`) for what it needs, then loads the details of one action with `get_action`. This keeps the context small, even with thousands of apps.
2. **Planning & Decisions**: The agent breaks your objective into an ordered array of **Decisions** (`AgentDecision`). Each decision encapsulates:
   - `tool`: The app to call (e.g. `virustotal`, `jira`, `slack`).
   - `action`: The exact action within that app (e.g. `get_ip_report`, `create_ticket`).
   - `fields`: Key-value parameters passed to the action.
   - `confidence`: Confidence score (0.0 to 1.0) for the selected action.
   - `reason`: A concise natural language explanation of why this step was selected.
   - `approval_required`: Set by Shuffle, not by the model. Shuffle ignores and strips any approval the model tries to set itself. See [Approvals](#approvals).
   - `data_filter`: Field-level extraction rules to keep context windows compact and cost-effective.
3. **Execution**: Shuffle executes decisions sequentially. Calls are executed either directly against third-party APIs (`execution_mode: "direct"`) or normalized through Schemaless (`execution_mode: "singul"`). The core execution structures are defined in [`shuffle-shared`](https://github.com/shuffle/shuffle-shared).
4. **Context Update**: The filtered response from each tool feeds back into the agent's working memory to evaluate progress. In longer chats, older results are trimmed for the model on every turn: about 16,000 characters for the latest step, 6,000 for each of the 2 steps before it, and 1,200 for anything older. The full output is always kept in the run.
5. **Completion or Pause**:
   - If the task is fulfilled, the agent emits a `finish` decision and renders the final summary.
   - If the agent needs missing details, it emits an `ask` decision and pauses in `WAITING` status.
   - If a step needs approval, the run pauses until an operator approves or denies it. See [Approvals](#approvals).

#### The Agent Decision structure
Under the hood, every step the agent plans follows this JSON schema:

```json
{
  "i": 0,
  "tool": "virustotal",
  "action": "get_ip_report",
  "fields": [
    {"key": "ip", "value": "1.1.1.1"}
  ],
  "reason": "Check reputation of the suspicious IP extracted from the alert",
  "confidence": 0.95,
  "data_filter": "last_analysis_stats"
}
```

### Using the "Ask AI" button in Shuffle

Shuffle includes a persistent, context-aware **Ask AI** assistant available across every view in the platform (including Incidents, Workflows, Apps, and Documentation).

<!-- component:ask-ai label="Try Ask AI right now" input="How do I use agents in Shuffle?" -->

- **Context-Aware Intelligence**: Ask AI automatically detects your current route and active entity. If you are viewing an alert in Shuffle Security, it reads the alert observables; if you are in the workflow canvas, it inspects your active nodes and execution errors.
- **Automated Tool & Skill Injection**: Based on your location, Ask AI dynamically attaches the relevant MCP tools (e.g. `shuffle_incidents` when investigating a case, `shuffle_workflows_builder` when designing automations).
- **Non-Destructive Sideshifting Panel**: The assistant opens in a dedicated side panel that shifts page content instead of obscuring your canvas or incident workspace, allowing you to converse, inspect findings, and apply solutions simultaneously.

### Predefined Agent Skills

Agent Skills are specialized playbooks that combine specific tools with domain-tailored instructions. Shuffle provides these built-in skills out of the box. The skill picker on `/agents` currently shows **Build Workflow**, **Incident Handler** and **Vulnerability Agent** (all beta). Computer Use is coming soon:

| Skill | Shown in `/agents` as | Used by / aliases | Apps it covers | What it does |
|---|---|---|---|---|
| `workflow-builder` | Build Workflow (beta) | `workflow-builder`, `edit-workflow`, `build-workflows`, `workflow-edit` | `Shuffle_Workflows_Builder` | Builds and fixes workflows one node at a time, tested on real data |
| `incident-handler` | Incident Handler (beta) | `incident-handler`, `incident-response` | `shuffle_incidents` | Triage. Resolves benign alerts itself, and acts as an analyst copilot for real threats |
| `vulnerability-management` | Vulnerability Agent (beta) | `vulnerability`, `vulnerability-management`, `vulnerability-agent` | `shuffle_vulnerabilities` | Prioritises by real-world exploitability and gives remediation steps |
| `computer-use` | Coming soon | `computer-use`, `host-monitor-control` | None listed | Controls a desktop, browser or host with screenshots, commands, mouse and keyboard |

The old names (`build-workflows`, `incident-response`, `host-monitor-control`, `vulnerability`) keep working as aliases, so existing agents and prompts don't break.

- **Skills are playbooks:** Each skill is a `SKILL.md` file. Some, like `workflow-builder`, also have reference files that load only when they're needed.
- **Agents read the skill first:** When an agent or MCP client finds an app that has a skill, it's told to read that skill before it starts.
- **Skills as MCP prompts:** MCP clients get the skills as **MCP prompts** (`prompts/list` and `prompts/get`). Some clients, such as Claude Code, show them as slash commands.

Upcoming presets:
- **Support Agent (`support`)**: Navigates platform settings, runs connectivity diagnostics, and answers operational questions.
- **Detection Agent (`detection`)**: Drafts and tunes Sigma detection rules and pipelines to minimize false positives.
- **Handle Notifications (`handle-notifications`)**: Automates incoming incident triage, enrichment, and rule-based escalation.

### Using your own apps with an agent

The built-in skills ship with Shuffle. Your own integrations don't need a skill to be useful, because **every app is a tool**:

1. **Create an App or Playbook**: Any integration in Shuffle, custom Python script, or sub-workflow can be exposed as an agent capability.
2. **Attach it as a tool**: In [`/agents`](/agents), click `+ Tools` and add your app. The agent can then search for and use its actions.
3. **Use it in a workflow**: Add the app under **Allowed MCPs** on the AI Agent node (see [Using Agents in Workflows](#using-agents-in-workflows)). Adding it pre-approves it, so an unattended run can read and change data in that app without waiting. Deletes and workflow runs still ask, and an unattended run waits at those steps until someone approves them.
4. **Deploy**: Run it manually in `/agents`, trigger it from an incoming webhook, or schedule it to run as a background monitor.

## Debugging, Control & Transparency

Control and transparency are the foundational pillars of Shuffle's AI architecture. In security operations and enterprise automation, opaque black-box AI is unacceptable. Analysts and engineers must know exactly what prompt was sent to the model, which tool schemas were injected, how the model reasoned through intermediate steps, and the unedited response payload returned by the provider.

Shuffle records every single interaction with LLMs (whether cloud-hosted Gemini, OpenAI, Anthropic, or local inference engines like Ollama and vLLM) directly on the execution record under `llm_requests` and `llm_responses`.

<!-- component:agent-activity title="Live AI Executions & Debugger" subtitle="Real-time execution list from your tenant. Click any run to inspect its decision timeline, tool parameters, and raw LLM request/response logs." limit="5" top="5" -->

### The AI Executions List

In the web interface at [`/agents`](/agents) (and in the interactive panel above), Shuffle displays the **AI Executions** activity feed. This view aggregates all past and ongoing agent tasks across your tenant.

#### Execution Trigger Sources

Every execution row displays a badge indicating where the run originated:

| Source | Trigger Origin | Description |
|---|---|---|
| `Manual` | `/agents` UI | Operator triggered the run directly from the prompt composer. |
| `Workflow` | Workflow Canvas | An **AI Agent** workflow node executed the run as part of an automated playbook (`execution_mode: "direct"` or `"singul"`). |
| `Datastore automation` | Datastore / Enrichments | Fired automatically by datastore triggers (e.g. new incident alert enrichment in `shuffle-security_incidents`). |
| `Schedule` | Scheduled Trigger | Cron-based background agent monitoring or recurring threat hunts. |
| `Webhook` | Inbound HTTP | Triggered by an external webhook or third-party alert ingestion. |
| `Form` | Interactive Form | Triggered by a user form submission. |

#### Execution Lifecycle States

Agent executions progress through well-defined operational statuses:

- `RUNNING` / `EXECUTING`: The agent is actively planning, querying LLMs, or executing tool actions.
- `SUCCESS` / `FINISHED`: The agent completed its objective, emitted a final summary, and closed the run.
- `FAILED`: Execution stopped due to an unrecoverable error (e.g. tool API failure or script error).
- `ABORTED`: Run was manually stopped by an operator clicking the cancel button.
- `WAITING`: The run is paused waiting for operator input (e.g. clarifying questions or human approval for sensitive actions).
- `LIMIT_REACHED`: Synthetic status surfaced when the run terminated because an AI token or iteration ceiling was reached.

### Inspecting Runs: The Agent Execution Drawer

Clicking on any execution row opens the slide-out **Agent Execution Drawer** (`AgentExecutionDrawer`). The drawer provides two inspection modes:

1. **Simple / Timeline View**:
   - A sequential, human-readable timeline of every decision (`AgentDecision`) the agent made.
   - Shows which app and action were invoked (e.g. `virustotal.get_ip_report`, `jira.create_issue`), the parameters passed, runtime duration, and the resulting response.
   - Displays intelligent diagnosis banners if a run failed (e.g. authentication errors, missing permissions, rate limits, or malformed tool outputs).

2. **Raw JSON Debugger**:
   - At the bottom of the result panel, click **Debug** to expand the full JSON tree rendered via `react18-json-view`.
   - Large payload arrays (`llm_requests`, `llm_responses`, `observables`) are collapsed by default to keep the interface fast and responsive, but can be expanded with one click for forensic audit.
   - You can copy individual JSON branches or the complete raw execution payload directly to the clipboard.

### Understanding `llm_requests` & `llm_responses`

Shuffle attaches raw LLM payloads directly to the execution data returned by `/api/v1/streams/results`. This eliminates guesswork when prompt engineering or investigating unexpected model decisions.

#### 1. What is in `llm_requests`?

`llm_requests` contains an array of every outbound prompt sent to the inference endpoint. Each entry captures:

- `model`: The model identifier used for this inference step (e.g. `gemini-2.5-flash`, `gpt-4o`, `ollama/llama3`).
- `messages`: The complete message stack, including:
  - System instructions defining the agent's identity and constraints.
  - Context from previous turns and tool execution outputs.
  - Multimodal image attachments (e.g. base64 data URIs or image URLs from uploaded flowcharts or endpoint screenshots).
- `tools`: The full JSON schemas of every MCP app action exposed to the model for this step.
- `temperature` & parameters: Generation parameters governing randomness and sampling.

```json
[
  {
    "model": "gemini-2.5-flash",
    "temperature": 0.2,
    "messages": [
      {
        "role": "system",
        "content": "You are a Shuffle Security Agent. Analyze the provided indicators and recommend containment steps."
      },
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "Investigate suspicious outbound communication to 198.51.100.23 reported on host-prod-04."
          }
        ]
      }
    ],
    "tools": [
      {
        "type": "function",
        "function": {
          "name": "virustotal_get_ip_report",
          "description": "Retrieve reputation and threat report for an IP address",
          "parameters": {
            "type": "object",
            "properties": {
              "ip": { "type": "string", "description": "IPv4 or IPv6 address" }
            },
            "required": ["ip"]
          }
        }
      }
    ]
  }
]
```

#### 2. What is in `llm_responses`?

`llm_responses` records the verbatim response from the model provider before Shuffle parses it into decisions:

- `choices`: Array of generation candidates containing message roles and tool calls.
- `message.tool_calls`: Structured function call invocations generated by the model with action names and arguments.
- `finish_reason`: Indicates why the model stopped generating (`tool_calls`, `stop`, `length`, etc.).
- `usage`: Exact token consumption statistics (`prompt_tokens`, `completion_tokens`, `total_tokens`), critical for cost monitoring and diagnosing context truncation.

```json
[
  {
    "id": "chatcmpl-9xL829",
    "choices": [
      {
        "index": 0,
        "finish_reason": "tool_calls",
        "message": {
          "role": "assistant",
          "content": null,
          "tool_calls": [
            {
              "id": "call_vt_01",
              "type": "function",
              "function": {
                "name": "virustotal_get_ip_report",
                "arguments": "{\"ip\": \"198.51.100.23\"}"
              }
            }
          ]
        }
      }
    ],
    "usage": {
      "prompt_tokens": 1240,
      "completion_tokens": 38,
      "total_tokens": 1278
    }
  }
]
```

### Multimodal Attachments in Debugging

When an agent processes screenshots, network diagrams, or image observables, the image is encoded and tracked inside `llm_requests`:

- Any image sent to the model (as a `data:image/...;base64` URI or HTTP URL) is indexed.
- The UI surfaces an image attachments control in the header bar of the execution view showing the thumbnail count.
- Analysts can click the attachment badge to view thumbnails, expand full-resolution captures, and verify exactly what visual information the model evaluated.

### Reasoning Effort & Approvals

Shuffle gives operators granular governance over how agents deliberate and act:

- **Reasoning Effort Levels**:
  - `minimal`: Rapid single-step lookups (e.g. single indicator reputation query).
  - `low`: Short 2-3 step operational sequences.
  - `medium`: Default balanced mode for incident triage and investigation.
  - `high`: Deep recursive planning that cross-references multiple data sources and tests intermediate hypotheses.
- **Clarifying Questions**: When input data is ambiguous or required parameters are missing, the agent emits an `ask` decision, pauses in `WAITING` status, and presents a structured question.
- **Action Approvals**: Before the agent reads or changes data in an app you haven't added as a tool, and before any delete or workflow run, Shuffle pauses the run and asks you to approve it. See [Approvals](#approvals).
- **Continuations**: After an execution finishes, operators can type follow-up questions or corrective prompts in the continuation field to keep the conversation going without losing state.

### Approvals

**Shuffle decides what needs approval, not the model.** The agent can't approve its own steps. If the model tries to grant itself an approval, Shuffle removes it and still asks you.

When a step needs approval, the run pauses and shows an approval card with the action, the data it will send, and what your approval covers. Pick **Allow for this chat** or **Deny**.

![Shuffle Agent asking for approval before creating a Datadog notebook](https://github.com/shuffle/shuffle-docs/blob/master/assets/shuffle_agent_approval.png?raw=true)

#### What gets asked, and what one approval covers

These rules apply when the agent uses an app you haven't added as a tool. For apps you've added, see [Apps you add are pre-approved](#apps-you-add-are-pre-approved).

| Step type | Asks? | One approval covers |
|---|---|---|
| Building or editing workflows | No | Nothing to approve. Edits are drafts until saved. |
| Shuffle's own apps (incidents, vulnerabilities, files) | Writes run, deletes ask | For deletes, that one call |
| Reading an app | Yes | Reading that app with that account, for the rest of the chat |
| Changing data in an app | Yes | That action, with that account, on those same targets, for the rest of the chat. It also covers reading that app. |
| Deleting | Always | That one call only |
| Running Python (`execute_python`) | Yes | That exact code. Any change asks again. |
| HTTP requests | Yes | That method and URL, for the rest of the chat |
| Running a workflow | Yes | Re-runs while the workflow's data-changing steps stay the same |
| Actions Shuffle knows nothing about | Yes | That exact call only |

#### How targets work

An approval for a change is tied to its **targets**. Shuffle takes the targets from the path and query parameters, and from body fields such as `channel`, `to`, `project`, `repo` and `database`, plus any field whose name ends in `id` or `ids`. Email recipients are read even from raw Gmail messages.

So approving "update ticket A" doesn't approve "update ticket B", because the ticket ID is a target.

When an action has no target fields, the approval card says **"to any target"**. For example, creating a Datadog notebook has no target, so one approval covers creating any notebook for the rest of that chat.

#### If you deny a step

The agent is told not to retry it or do the same thing another way. That step is refused for the rest of the chat.

#### If a step timed out

If the last attempt of an approved step timed out, Shuffle asks again, even though the step was approved before. The approval card warns: *"The last attempt timed out and may have gone through. Check before approving."* Check the target app before you approve again.

#### Apps you add are pre-approved

Adding an app as a tool on [`/agents`](/agents), or under **Allowed MCPs** on the AI Agent node, is your approval for the agent to use it. Reads and changes in that app run without asking.

Two kinds of steps still ask, even for apps you've added:

- **Deletes:** every time, one call per approval.
- **Running a workflow:** following the rules in the table above.

Picking tools also limits the agent to those apps. If you want the agent to ask before every read and change, don't pick any tools: it can then use any app in your catalog, and asks following the table above.

### How Shuffle decides if an action reads, writes or deletes

Both approvals and MCP confirmations depend on how an action is labelled. Shuffle decides in this order:

1. `x-shuffle-safety: read | write | destructive` on the operation in the app's OpenAPI spec.
2. Shuffle's reviewed list, which is checked by hand.
3. The HTTP method. `GET` and `HEAD` count as reads, `DELETE` counts as a delete, and everything else, including `POST`, counts as a write.

After that, the action's name can only make the result stricter, never lower it: a removal verb makes it a delete, and a change verb turns a read into a write.

**To fix a wrong label,** add `x-shuffle-safety` to the operation in the app's OpenAPI spec. For example, mark a `POST` that only searches or compares data as `read`.

**Hidden parameters:** some parameters are filled in from your saved credentials or by Shuffle, and are never set by the AI: `apikey`, `api_key`, `url`, `access_token`, `username_basic`, `password_basic`, `authorization`, `headers`, `queries`, `ssl_verify` and `to_file`.

### Programmatic Debugging via API

You can query agent activity and inspect raw `llm_requests` / `llm_responses` directly from terminal scripts, CI pipelines, or your SIEM.

#### 1. List Recent Agent Executions

Search for agent runs across your tenant using the workflow search endpoint:

```bash
curl -X POST "https://shuffler.io/api/v1/workflows/search?top=10" \
  -H "Authorization: Bearer $SHUFFLE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "workflow_id": "AGENT",
    "limit": 10,
    "cursor": ""
  }'
```

#### 2. Fetch Raw Execution Data & LLM Traces

Retrieve the complete execution output, decision timeline, and raw LLM traces using the streams endpoint:

```bash
curl -s -X GET "https://shuffler.io/api/v1/streams/results?execution_id=c1a2b3d4-e5f6-7890-abcd-ef1234567890" \
  -H "Authorization: Bearer $SHUFFLE_API_KEY"
```

To extract only the raw `llm_requests` and `llm_responses` using `jq`:

```bash
# Extract outbound LLM requests
curl -s -X GET "https://shuffler.io/api/v1/streams/results?execution_id=c1a2b3d4-e5f6-7890-abcd-ef1234567890" \
  -H "Authorization: Bearer $SHUFFLE_API_KEY" \
  | jq '.results[] | select(.action.app_name=="AI Agent") | .result | fromjson | .llm_requests'

# Extract inbound LLM responses & token usage
curl -s -X GET "https://shuffler.io/api/v1/streams/results?execution_id=c1a2b3d4-e5f6-7890-abcd-ef1234567890" \
  -H "Authorization: Bearer $SHUFFLE_API_KEY" \
  | jq '.results[] | select(.action.app_name=="AI Agent") | .result | fromjson | .llm_responses'
```

---

## Model Context Protocol (MCP) & External Clients

The Model Context Protocol (MCP) standardizes how AI models discover and execute tools. In Shuffle, **every app in your catalog is available over MCP** through one URL, enabling seamless interoperability with internal agents as well as external AI platforms like ChatGPT, Claude and Cursor.

<!-- component:try-mcp app="Shuffle Tools" -->

### One URL for every app

Your own AI does the work itself, step by step, in your chat. Add your region's URL as a custom connector in your AI client and sign in with Shuffle:

| Region | URL |
|---|---|
| Global / UK | `https://shuffler.io/api/v1/mcp` |
| Europe | `https://frankfurt.shuffler.io/api/v1/mcp` |
| Australia | `https://au.shuffler.io/api/v1/mcp` |
| Canada | `https://ca.shuffler.io/api/v1/mcp` |

This one endpoint covers all your apps, including any app you connect later. The older per-app endpoints (`/api/v1/apps/{app_id}/mcp`) still work for existing setups, but new setups should use the single URL.

#### The four tools

The server exposes exactly four tools. Your AI asks Shuffle what it needs, then pulls the details of only the action it picked, so the AI's context stays small whether you've connected 3 apps or 300.

| Tool | What it does |
|---|---|
| `search` | With no arguments, lists the apps you can use. With a `query`, finds matching actions ranked across all apps. With only an `app`, lists that app's actions. |
| `get_action` | Returns one action's exact arguments, its safety level (read, write or delete), whether the app is ready, and a `connect_url` if it isn't. Call it before `read` or `write`. |
| `read` | Runs actions that only look at data. It refuses anything that isn't a read and tells the client to use `write`. |
| `write` | Runs everything else. Changes in Shuffle's own apps, such as building a workflow or creating an incident, run right away. Deletes, and any change in a third-party app, return `needs_confirm`: the client should tell you what will happen, and call `write` again with `confirm: true` once you agree. |

Shuffle's own features are available through the same four tools: workflows and the workflow builder, incidents, vulnerabilities, files, users and orgs. Which of these you see depends on the apps available in your region.

#### Optional arguments

- `environment`: Runs the action on a named on-prem Orborus environment, so data that has to stay on-prem stays on-prem. An unknown name fails and lists the available environments.
- `auth_id`: Picks one of several saved credentials for the same app, such as prod and staging Jira. It's checked against your org and the app.

Both apply to third-party apps only. Shuffle's own apps run inside Shuffle and ignore them.

To run a whole workflow on an on-prem environment, set `execution_environment` when the workflow builder creates it. Every node it adds then runs there. Choosing a different location for each node, to mix cloud and on-prem in one workflow, isn't supported over MCP yet.

#### Results

- Results from third-party apps are capped at about 60,000 characters (60,000 bytes). When a result is cut, it includes a `truncated` note telling the client to narrow the request.
- A `needs_confirm` result is not marked as an error.
- Items the AI creates, like a workflow or an incident, can come back with a resource link, if their app supports it.

#### Apps that aren't connected

If an app has `ready: false`, the result includes a `connect_url`. You connect the app and add its credentials in Shuffle yourself. The AI can't do that for you.

#### Who the AI acts as

Every call runs as you, in your active Shuffle org. The OAuth connection's limits on apps and tools are checked on every `read` and `write` call. If the connection isn't allowed to use an app or tool, the call fails with "This connection isn't allowed to use X". MCP calls can't switch orgs yet.

#### Reads, writes and approvals

Over MCP, reads and changes in Shuffle's own apps run right away. Deletes, and changes in third-party apps, only run once they're confirmed.

**The Shuffle Agent and MCP handle approvals differently.** The [Shuffle Agent](#approvals) has approvals built into Shuffle's backend: Shuffle holds the step and runs it only after a person approves it, and the AI can't get around that. Over MCP, `needs_confirm` is only a nudge to the AI. It tells your AI client to check with you first, but the client sends `confirm: true` itself, and Shuffle can't tell whether a person agreed. Proper approvals for Shuffle MCP, enforced by Shuffle the same way as for the Shuffle Agent, are coming soon. Until then, if a person has to approve each step, use the Shuffle Agent.

The single `/api/v1/mcp` endpoint is available on Shuffle Cloud. It isn't in the self-hosted release yet.

#### Skills as MCP prompts

MCP clients get Shuffle's [skills](#predefined-agent-skills) as MCP prompts (`prompts/list` and `prompts/get`), and some clients, such as Claude Code, show them as slash commands.

#### Example prompts

- "What apps can I use through Shuffle?"
- "List my 10 most recently edited workflows and the apps they use."
- "Check 185.220.101.1 in AbuseIPDB through Shuffle."

![Listing recent workflows and the apps they use through Shuffle MCP](https://github.com/shuffle/shuffle-docs/blob/master/assets/shuffle_mcp_list_workflows.png?raw=true)

### Adding new MCP tools (and generating them on the fly)

In Shuffle, every app is an MCP tool. If an integration exists in your tenant, your agents (and external clients like Claude or ChatGPT) can already find and use it.

When you need an integration that is not in Shuffle yet, you don't have to write Python wrappers, build Docker images, or wait for someone else to build it. You can add or generate them in three ways:

#### 1. Generate from API documentation (on the fly)
If a tool or service has web API documentation, you can generate an MCP tool on the spot without writing code:

1. In [`/agents`](/agents), click `+ Tools` (or go to `/apps`) and click **Add App**.
2. Paste the documentation URL (for example, `https://api.abuseipdb.com/api/v2/docs` or a Swagger UI page).
3. Shuffle's `doc-to-openapi` engine reads the page, extracts the endpoints, parameters, request bodies, and auth methods, and generates a clean OpenAPI 3.0 spec.
4. Shuffle validates the spec against `POST /api/v1/verify_openapi` and registers it directly on your tenant.

This takes about 15 seconds. No Docker builds or service restarts required. Add your API key in the credentials card, and the tool is immediately usable in your prompt.

#### 2. Import an OpenAPI or Swagger file
If you already have an OpenAPI (v2/v3) or Swagger spec file:
* Paste or upload the JSON or YAML spec directly in the **Add App** modal.
* Or POST it to the API:
  ```bash
  curl -X POST "https://shuffler.io/api/v1/verify_openapi" \
    -H "Authorization: Bearer $SHUFFLE_API_KEY" \
    -H "Content-Type: application/json" \
    -d @my-api-spec.json
  ```
Shuffle parses the paths and creates the MCP actions automatically.

#### 3. Custom Python apps and scripts
If you need to query an internal database, run an SSH command, or parse a proprietary format that does not have a REST API:
1. Go to `/apps/new` to open the App Creator.
2. Define your actions and write your Python code in the execution block.
3. Save the app.

Because every Shuffle app is available over MCP automatically, your Python code is immediately callable by agents on [`/agents`](/agents) and externally through the `search`, `get_action`, `read` and `write` tools on `/api/v1/mcp`.

### How OAuth2 Authentication Works

Shuffle provides a full-featured OAuth 2.0 Authorization Code flow with PKCE (`code_challenge` / `code_challenge_method=S256`) to allow external applications to connect securely to your tools:

```
External AI (ChatGPT / Claude)             Shuffle OAuth Server                Your Tenant Tools
           │                                        │                                  │
           │ ── 1. Redirect to /oauth/authorize ──> │                                  │
           │                                        │ (User signs in to Shuffle        │
           │                                        │  with email and password)        │
           │ <── 2. Return Authorization Code ───── │                                  │
           │                                        │                                  │
           │ ── 3. Exchange Code for Token ───────> │                                  │
           │ <── 4. Access Token Issued ─────────── │                                  │
           │                                                                           │
           │ ── 5. Standard MCP tools/call (Bearer Token) ───────────────────────────> │
```

- **Sign in with your Shuffle account**: When you add Shuffle to your AI client, it opens Shuffle's login page. Sign in with your Shuffle email and password. You don't paste an API key into the AI client.
- **Your access, nothing more**: The connection acts as your Shuffle user, so the AI can only do what your user can do.
- **Centralized Multi-App Gateway**: Unlike standard MCP setups where an external LLM must connect to dozens of separate servers, Shuffle functions as a centralized gateway. A single sign-in gives your AI client access to every app you've connected in Shuffle.

### Using Shuffle from Claude

**Claude.ai (Web & Desktop Connector):**
1. Go to [https://claude.ai/new#customize/connectors](https://claude.ai/new#customize/connectors).
2. Click **Add** in the top-right corner and select **Add custom connector**.
3. Enter a **Name** (e.g. `Shuffle`) and the **MCP server URL**: `https://shuffler.io/api/v1/mcp` (or your region's URL).
4. Click **Continue**, log in with Shuffle, and start using it in your chats.

Claude Desktop uses the same custom connector, which signs in with OAuth.

**Claude Code:**
```bash
claude mcp add --transport http shuffle https://shuffler.io/api/v1/mcp
```

In the Claude Code extension for VS Code, open **MCP servers**, choose **Add MCP server**, and enter the name `shuffle`, the **HTTP (remote)** transport and the URL `https://shuffler.io/api/v1/mcp`.

### Using Shuffle from ChatGPT, Cursor and other AI clients

Any AI client that supports remote MCP servers can connect to Shuffle. The steps are the same in every client; only where you find the setting is different:

1. Open your client's MCP settings and add a custom MCP server. Some clients call it a connector or a plugin.
2. Choose the **HTTP** transport. Some clients call it remote or streamable HTTP. Don't choose stdio or the older SSE transport.
3. Enter a name, such as `shuffle`, and your region's URL, such as `https://shuffler.io/api/v1/mcp` (see the [region table](#one-url-for-every-app)).
4. Leave any headers or API key fields empty.
5. Save. Your client opens Shuffle's login page. Sign in with your Shuffle email and password.
6. To check that it works, ask: *"What apps can I use through Shuffle?"*

![Adding the Shuffle MCP server as an HTTP connector](https://github.com/shuffle/shuffle-docs/blob/master/assets/shuffle_mcp_add_server.png?raw=true)

---

## Schemaless: Data Standardization with OCSF

One of the largest hurdles in security automation is data fragmentation: an IP reputation alert looks different in Splunk, Elastic, CrowdStrike, and Microsoft Defender. 

[Schemaless](https://schemaless.org) eliminates vendor lock-in by standardizing disparate security data against the **Open Cybersecurity Schema Framework (OCSF)**.

### How Schemaless Works

```
Raw Alerts of any format                  Schemaless Normalization            Standardized OCSF Output
┌───────────────────────┐                 ┌──────────────────────┐            ┌────────────────────────┐
│ Splunk / Elastic SIEM │ ──┐             │                      │            │ OCSF Class 2001:       │
├───────────────────────┤   ├───────────> │    Context Mapping   │ ─────────> │ Security Incident /    │
│ CrowdStrike / Defender│ ──┤             │   + Deterministic    │            │ Finding                │
├───────────────────────┤   │             │   OCSF Translation   │            │ (Uniform Observables)  │
│ Jira / TheHive Alerts │ ──┘             │                      │            └────────────────────────┘
└───────────────────────┘                 └──────────────────────┘
```

1. **Context-Aware Mapping**: Schemaless uses LLMs to understand the semantic context of incoming alerts and telemetry, regardless of the vendor's naming conventions.
2. **Deterministic Schema Enforcement**: The mapping is translated into deterministic rules conforming to standardized OCSF categories (e.g. Security Finding, Authentication Event, Network Activity).
3. **Portability for Agents**: Because data is normalized, Shuffle Agents and playbooks do not need custom parsers for each vendor. An agent trained to investigate an OCSF Security Finding can triage alerts originating from any SIEM or EDR automatically.

Learn more and explore the schemas at [schemaless.org](https://schemaless.org).

---

## Using Agents in Workflows

You can drag and drop AI Agents as native nodes inside any Shuffle workflow canvas to merge autonomous reasoning with deterministic business logic.

<img width="1018" height="227" alt="AI Agent in workflow" src="https://github.com/user-attachments/assets/de6fddbc-a9d1-4456-85d9-2b3ac4aee8ba" />

### 1. Add the AI Agent node
1. Open any workflow in [`/workflows`](/workflows).
2. Search for **AI Agent** in the left-hand app panel.
3. Drag the node onto the canvas and connect it to your trigger or preceding action.

### 2. Configure the Node
Click on the node to configure its parameters in the right-hand panel:
- **Input Prompt (`input`)**: Natural language instructions for the agent. Use workflow variable substitution (e.g. `Investigate alert: $webhook.body.details and check $webhook.body.ip in VirusTotal`).
- **Allowed MCPs**: Restrict the agent's tool access to specific apps (e.g. only allow `virustotal` and `jira`). Adding an app here also pre-approves it, so the agent reads and changes data there without asking. Deletes and workflow runs still ask, and an unattended run that reaches one waits until someone approves it (see [Approvals](#approvals)).
- **Reasoning Effort**: Choose between `minimal`, `low`, `medium`, or `high`.
- **Environment**: Designate execution on Shuffle Cloud or a local on-premises worker.

### 3. Consume Downstream Structured Output
The AI Agent returns a structured JSON payload available to subsequent workflow nodes:
- `$ai_agent.output` / `$ai_agent.message`: The final textual conclusion or executive summary.
- `$ai_agent.decisions`: Full array of individual tool calls, parameters, and action results.
- `$ai_agent.execution_id`: The execution ID for streaming or auditing.
- `$ai_agent.llm_requests`: Array of verbatim outbound inference prompts and tool schemas.
- `$ai_agent.llm_responses`: Array of verbatim model responses, token counts, and reasoning traces.

### Building & Editing Workflows with AI

Shuffle provides natural language workflow generation directly inside the workflow builder:
- **Describe Your Goal**: Type a natural language description (e.g. *"When a phishing email is reported in Outlook, extract URLs, scan with VirusTotal, and create a Jira ticket if malicious"*).
- **Flowchart Upload**: Upload an image of an architecture diagram or flowchart. Shuffle's multimodal models parse the nodes and connections to generate the workflow canvas.
- **Workflow Chat Widget**: Use the inline chat assistant at the bottom of the canvas to make iterative updates (e.g. *"Add a Slack notification after the VirusTotal check"*).

The builder works like this:
- It's instructed to build one node at a time and test each node on real data.
- Agent edits stay a draft for up to 24 hours until they're saved.
- `$references` are made lowercase automatically.
- Before it finishes, it checks the workflow for hardcoded secrets, missing credentials and broken references.

---

## Architecture & Deployment Models

Shuffle's AI architecture is designed for enterprise scalability, regulatory compliance, and total environment flexibility.

### Cloud Architecture

In Shuffle Cloud, the architecture separates control plane orchestration from model execution:
- **Regional Model Routing**: When an agent or workflow makes an AI call, Shuffle checks the tenant's regional setting (`SHUFFLE_GCE_LOCATION`). Requests are routed to regional Google Cloud Platform (Vertex AI / Gemini) clusters within your legal jurisdiction (e.g. EU or US data boundaries).
- **Tenant Isolation**: Model contexts and conversation memories are strictly isolated per tenant. No data from your prompts or tools is ever used to train foundational models.

<!-- ARCHITECTURE_DIAGRAM_CLOUD: High-level cloud architecture showing regional GCP Vertex AI routing and tenant boundaries -->
<div align="center">
  <p><em>(Shuffle Cloud Architecture: Regional Google Cloud Vertex AI / Gemini routing and tenant isolation)</em></p>
</div>

### On-Premises Architecture

Shuffle's on-premises deployment allows you to run all automation, agent decisions, and tool executions inside your own datacenter or private VPC:

- **Mode 1: Cloud Sync (Hybrid / Zero-GPU Infrastructure)**:
  - On-premises Shuffle Backend and Orborus workers handle 100% of network traffic, credentials, and app actions locally.
  - When an AI node or agent runs, the Backend sends an outbound HTTPS request to `https://shuffler.io/api/v1` authenticated by your `/admin` Cloud Sync key.
  - Inference runs on Shuffle Cloud's managed regional infrastructure, returning decisions back to the local backend.
- **Mode 2: Air-Gapped / Isolated (Zero Outbound Connectivity)**:
  - Shuffle connects exclusively to local inference servers (Ollama, vLLM, LM Studio, or local corporate gateway) over your internal network.
  - No connection to Shuffler.io is required or attempted.

<!-- ARCHITECTURE_DIAGRAM_ONPREM: On-premises architecture comparing Cloud Sync outbound inference vs Air-Gapped local LLMs -->
<div align="center">
  <p><em>(Shuffle On-Premises Architecture: Cloud Sync hybrid inference vs. 100% air-gapped local model execution)</em></p>
</div>

### Open-Source Algorithm References

Key components of Shuffle's agentic decision engine, execution loop, and MCP protocol parsers are open source and can be inspected in the official repository:
- Core data types and execution primitives: [`shuffle-shared`](https://github.com/shuffle/shuffle-shared)

---

## Agent & AI APIs

All AI and Agent features in Shuffle can be accessed programmatically via REST and JSON-RPC APIs:

- **[Run an Agent Action](/docs/API#run-an-agent-action)**: `POST /api/v1/agent` — Launches asynchronous agent tasks, returning an `execution_id` and stream authorization.
- **[Search Agent Executions](/docs/API#search-agent-executions)**: `POST /api/v1/workflows/search?top={n}` — Lists agent workflow executions, trigger sources, and statuses across your tenant.
- **[Get Execution Results & LLM Traces](/docs/API#get-stream-results)**: `GET /api/v1/streams/results?execution_id={id}` — Streams real-time decision updates and returns complete `llm_requests` and `llm_responses` payloads.
- **[Run an MCP Action](/docs/API#run-an-mcp-action)**: `POST /api/v1/mcp` — Runs the `search`, `get_action`, `read` and `write` tools via the standardized MCP `tools/call` method.
- **[Single App MCP (legacy)](/docs/API#single-app-mcp)**: `GET / POST /api/v1/apps/{app_id}/mcp` — Scopes MCP interactions to a single tool integration. New setups should use `/api/v1/mcp`.
- **[Listing Available Tools](/docs/API#listing-available-tools)**: `POST /api/v1/mcp` (method: `tools/list`) — Returns the four MCP tools and their JSON schemas.
- **[MCP Prompts](/docs/API#mcp-prompts-skills)**: `POST /api/v1/mcp` (methods: `prompts/list`, `prompts/get`) — Returns Shuffle's skills as MCP prompts.
- **[Discovery Endpoints](/docs/API#discovery-endpoints)**: REST endpoints for finding actions, skills, workflows and connected apps.
- **[Chat Completions](/docs/API#chat-completions)**: `POST /api/v1/chat/completions` — Direct OpenAI-compatible chat completions interface powered by Shuffle AI credits or local models.
- **[Initialize Connection](/docs/API#initialize-mcp-connection)**: `POST /api/v1/mcp` (method: `initialize`) — Performs protocol version handshake.
- **[Ping MCP Service](/docs/API#ping)**: `POST /api/v1/mcp` (method: `ping`) — Health check validating agent service availability.

---

## Troubleshooting

- **Local LLM Connection Refused**:
  - Verify that your local inference server (e.g. Ollama or LM Studio) is running and accessible from the machine hosting Shuffle Backend.
  - If Shuffle runs inside Docker, ensure you use `http://host.docker.internal:11434/v1` or the host's LAN IP rather than `localhost`.
- **Cloud Sync Not Working on On-Prem**:
  - Check **`/admin` -> Cloud Sync** and ensure your Shuffler.io API key is valid and connected.
  - Verify that your firewall allows outbound HTTPS traffic from the backend container to `https://shuffler.io/api/v1`.
- **OAuth2 Redirect Errors in ChatGPT / Claude**:
  - Ensure the redirect URI configured in ChatGPT or Claude Desktop matches your Shuffle tenant domain exactly.
  - Make sure you finished signing in on the Shuffle login page your AI client opened, and that you used the URL for your Shuffle region.
- **MCP Errors and Messages**:

  | Message | What it means |
  |---|---|
  | `needs_confirm` / "Not run yet: this changes data in X" | Normal. It's a nudge for your AI client to check with you before it confirms. Shuffle doesn't enforce it yet (see [Reads, writes and approvals](#reads-writes-and-approvals)). |
  | "X is a write action. Use write." (or "a destructive action") | The client used `read` for something that changes data. |
  | `ready: false` and a `connect_url` | Connect the app in Shuffle. |
  | "This connection isn't allowed to use X" | This connection is limited to certain apps or tools. Remove the connector and add it again, or ask your Shuffle admin. |
  | "Environment X not found. Available: ..." | There's a typo in the on-prem environment name. |
  | "Credential X is for A, not B" / "not found in this org" | Wrong `auth_id`. |
  | `truncated` | Narrow the request with filters or limits. |
  | "The last attempt timed out and may have gone through" | Check the target app before you approve again. |
  | An app is connected, but calls fail with a missing host or URL | The saved credential has no base URL. Edit the credential and add it. |

  MCP calls run in your active Shuffle org. There's no way to switch orgs over MCP yet.
- **Multimodal Flowchart Upload Fails**:
  - Image recognition requires a vision-capable model (such as Gemini 2.5/3.0 Flash on Shuffle Cloud, or a vision model like `llava` on local Ollama).

Need additional assistance? Reach out to the Shuffle team at [support@shuffler.io](mailto:support@shuffler.io) or join our community discussions.
