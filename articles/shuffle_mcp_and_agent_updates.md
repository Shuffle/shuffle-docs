# What's New with Shuffle MCP and Shuffle Agent

We're shipping two AI updates that run on the same engine. The difference is whose AI does the work:

- **Shuffle MCP, rebuilt:** bring your own AI (Claude, ChatGPT, Cursor or your own agent) and let it work directly with every app you've connected in Shuffle.
- **Shuffle Agent, improved:** our own agent at [shuffler.io/agents](https://shuffler.io/agents). It's now stricter about asking before it touches your data.

## Shuffle MCP, rebuilt

The old MCP handed your request to Shuffle's agent, which then decided what to do. Your AI couldn't see the steps and you couldn't steer them. Now your AI does the work itself, step by step, in your chat.

**One URL for everything:** Before, each app had its own MCP endpoint, so ten tools meant ten connectors. Now one endpoint covers all of them, including any app you connect later:

```
https://shuffler.io/api/v1/mcp
```

The per-app endpoints still work, so existing setups won't break.

**3,000+ apps, without loading 3,000 tools:** Your AI asks Shuffle what it needs, for example "create a Jira ticket" or "look up this IP", and gets back the matching actions ranked across all your apps. Then it pulls the details of only the action it picked. This keeps your AI's context small and its choices accurate, whether you've connected 3 apps or 300.

**Credentials never leave Shuffle:** If an app isn't connected yet, your AI tells you, and you add the credentials yourself in Shuffle. If you have several accounts for the same app, such as prod and staging Jira, your AI can pick which one to use.

Your AI can:

- **Build workflows:** Create a workflow, add and connect nodes, set triggers and save it. Changes stay a draft until your AI saves, so a half-finished edit never reaches a live workflow.
- **Choose where workflows run:** Run a workflow in Shuffle's cloud or on your own Orborus runner, so data that has to stay on-prem stays on-prem.
- **Find what you already have:** List and search your workflows, apps and connected accounts, and inspect recent runs to see what failed and why.
- **Handle incidents and vulnerabilities:** Work with Shuffle's incident and vulnerability records directly.

![Listing recent workflows and the apps they use through Shuffle MCP](https://github.com/shuffle/shuffle-docs/blob/master/assets/shuffle_mcp_list_workflows.png?raw=true)

**Changes need a confirmation:** reads run right away; writes and deletes only run once they're confirmed.

## Shuffle Agent, improved

The agent at [shuffler.io/agents](https://shuffler.io/agents) runs on the same engine, so everything above is available there too. What's new:

**Approvals enforced by Shuffle:** Before, adding an app to the agent counted as permission to use it. Now the agent stops and asks you, and Shuffle won't run the step until you approve:

- **Reads:** asked once per account, per chat.
- **Changes:** asked for each action on each target, so approving "update ticket A" doesn't approve "update ticket B".
- **Deletes:** asked every time.

![Shuffle Agent asking for approval before creating a Datadog notebook](https://github.com/shuffle/shuffle-docs/blob/master/assets/shuffle_agent_approval.png?raw=true)

## Which should you use?

| | Shuffle Agent | Shuffle MCP |
|---|---|---|
| **Where it runs** | In your browser, on Shuffle | In your own AI client or agent |
| **Whose AI** | Ours | Yours |
| **Approvals** | Enforced by Shuffle: reads once per account, every change, every delete | Upcoming |
| **Best for** | Analysts who want a guided assistant with strict approvals | Teams already living in Claude, ChatGPT or Cursor, or building their own agents |

## Get started

**Shuffle Agent:** open [shuffler.io/agents](https://shuffler.io/agents).

**Shuffle MCP:** add your region's URL as a custom connector in your AI client and sign in with Shuffle:

| Region | URL |
|---|---|
| Global / UK | `https://shuffler.io/api/v1/mcp` |
| Europe | `https://frankfurt.shuffler.io/api/v1/mcp` |
| Australia | `https://au.shuffler.io/api/v1/mcp` |
| Canada | `https://ca.shuffler.io/api/v1/mcp` |

![Adding the Shuffle MCP server as an HTTP connector](https://github.com/shuffle/shuffle-docs/blob/master/assets/shuffle_mcp_add_server.png?raw=true)

## Learn more

For the full details on agents, approvals, skills and connecting MCP clients, see the [AI documentation](https://shuffler.io/docs/AI).
