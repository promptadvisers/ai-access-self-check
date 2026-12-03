# Find the controls in your own setup

Start with one existing connection and the smallest task you need it to do. Write down the account you are inspecting. The assistant, connected provider, and hosting platform can each hold a separate permission. A prompt can help sort the evidence you collect. Some apps call these connections MCP servers. MCP is a standard way for assistants to connect to tools.

## Where to start

| My setup | First place to look | Confirm before you rely on it |
| --- | --- | --- |
| **Claude web or Desktop** | Open **Customize > Connectors**, pick one connector, and look for **Permissions**. Some builds expose connectors through **Plugins**. | Check the tool’s permission and the conversation’s approval mode. In Claude’s documented Auto mode, some tools marked **Needs approval** can run without waiting for you. **Always ask**, where available and supported for your task, has a different effect. Check the provider account separately. [Connector settings](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) · [Permission modes and Always ask](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) |
| **Codex in a terminal or editor** | In the terminal for the workspace that runs Codex, use `codex mcp list` to list configured MCP servers. In an interactive CLI session, use `/mcp` to see active servers. In the editor extension, open the gear menu and choose **MCP servers**. | Configured servers and visible tools tell you where to inspect. Confirm the workspace, provider grant, and actual actions separately. Keep unredacted config and authentication output off shared screens. [Codex MCP docs](https://developers.openai.com/codex/mcp) |
| **Gemini on the web** | In Gemini, open **Customize > Connectors** and locate the app. | Check that you are in the account you intended. Use the provider’s settings for a separate authorization grant or key. Disconnect options and provider behavior vary. [Gemini connected apps](https://support.google.com/gemini/answer/13695044) |
| **A cloud job** | Open the job’s settings. Identify its service account or equivalent job identity. Open the specific resource it uses and find that account’s access. | Check the permission on that resource and any inherited roles. If the job needs a vendor key, inspect the access to its cloud vault entry and the permissions set at the vendor. [Cloud Run job identity](https://docs.cloud.google.com/run/docs/configuring/jobs/service-identity) · [Cloud Run job secrets](https://docs.cloud.google.com/run/docs/configuring/jobs/secrets) |
| **A local or remote editor that uses a vault** | Identify the machine where the tool runs. Open the vault you already use, find the item, and keep its value hidden. | Check the supported way the tool gets the key. For 1Password, choose **Copy Secret Reference** on the field when your tool supports a reference. Find the issuer’s permission setting separately. [1Password references](https://www.1password.dev/cli/secret-references) · [1Password CLI launch method](https://www.1password.dev/cli/reference/commands/run) |

If you do not have admin access, write down who does. Ask them to confirm the specific app, account, and allowed action. Leave production settings alone while you gather evidence.

## What counts as evidence?

| You see | You can say | Check next |
| --- | --- | --- |
| A connector appears in the settings list | This assistant knows about the connector. | Which account is connected? What did the provider grant it? |
| A tool is called “Read only” | The assistant displays that label. | Which tool and data does the job use? What account-level access is available? |
| One read in the activity record | This record shows one read. | Inspect the request and result. Check the issuer’s permission settings separately. |
| “Needs approval” | This is one setting that applies to the tool. | Which approval mode applies? Does it require a human click for this action? |
| “Disconnected” in the assistant | The connection is off in this view. | Confirm that the provider grant or key is inactive too, when the setup has one. |
| A key sits in a vault | The vault stores it. | Which app can retrieve it? What can the key do at the issuer? |

For service links tied to Google, check [Google Account’s third-party connections](https://support.google.com/accounts/answer/13533235). Google separates sign-in links, grants to Google data, and permissions for a specific agent. Open the link that matches the access you want to inspect. Stopping an agent’s access to an app leaves the underlying account link in place.

## Share just enough to get a useful answer

A safe excerpt gives the assistant something it can interpret without sending your actual credentials or data. For example:

```text
Job: Read a public help page.
Connected app: Example Connector.
Visible actions: Read, Send.
Send approval label: Needs approval.
Permission mode: Unknown.
Key is stored in: Approved vault. Value omitted.
```

Crop account names, emails, file names, and unrelated browser content out of screenshots. Remove values from API keys, tokens, passwords, authorization headers, and private links. If you cannot tell what a line contains, leave it out and describe the setting in your own words.

## A finished check you can copy

| Question | Fictional example |
| --- | --- |
| Job | Help Page Assistant reads one public product help page and reports the heading. |
| Evidence of access | Connector shows a Read tool and a Send tool. Send is unnecessary. One approval setting appears, and the effective mode still needs a check. |
| Evidence of execution | Activity shows **Read** on a public example page with **Example Domain** as the result. |
| Off switch | Integration owner removes the assistant connection and checks whether the provider grant is still active. |
| Next action | Sam checks which settings control Send by Friday. If removing it affects other jobs, Sam identifies those owners before changing the shared connection. |

Use the [worksheet](SELF-CHECK.md) for your own version. If you find a real exposed key, switch to the [response card](KEY-EXPOSED.md).

[Return to the kit](README.md)
