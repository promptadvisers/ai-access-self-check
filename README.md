# Before You Give AI the Keys

[![Before You Give AI the Keys workshop companion from Prompt Advisers](assets/workshop-cover.jpg)](https://www.promptadvisers.com/)

A self-check kit for anyone who connects an AI assistant to work tools. Start with one job your team already does and one connector it already uses. By the end, you should be able to say what the assistant can do, point to proof of what it did, and show who can turn it off.

From Mark Kashef’s **ODSC AI for Work Summit** workshop. The examples use Claude, Firecrawl, 1Password, and Google Cloud. You can use the same questions in Codex, Gemini, an editor, or a hosted agent. The settings and buttons vary by product.

## Start here

**From the workshop?** [Download the full slide deck (PDF)](assets/workshop-slides.pdf). Exercises start on printed slides 19, 23, and 59 (PDF pages 21, 25, and 61), with an answer on the next slide. The [skill-safety bonus](SKILLS.md) starts on slide 66 (page 68), and the [plain-English OWASP appendix](OWASP.md) starts on slide 78 (page 80).

**First time here?** [Do the three workshop exercises](PRACTICE.md#three-exercises-you-can-do-from-your-seat). You can use paper or a chat assistant. Each exercise has an answer you can reveal when you’re ready.

**Working on a real setup?** [Find the controls for your app](FIND-THE-CONTROLS.md).

**Found an exposed key?** [Open the response card](KEY-EXPOSED.md) or [download the one-page PDF](assets/key-exposed-response-card.pdf).

| If you have | Do this | Leave with |
| --- | --- | --- |
| 5 minutes | [Pick one assistant and answer three questions](#the-five-minute-check) | A quick picture of who can do what |
| 15 minutes | [Run the self-check](#run-the-self-check) and fill in the [worksheet](SELF-CHECK.md) | An inventory of access and one improvement you can make |
| 30 minutes | [Rehearse the examples](EXAMPLES.md) with the [copy-and-paste prompts](PROMPTS.md) | A sample audit, a key map, and a response to a pasted key |

You can read everything in your browser. Open [PROMPTS.md](PROMPTS.md) and use the copy button on any prompt. For a local copy, use **Code > Download ZIP** on GitHub. The exercises work with fictional inputs. When you switch to your own setup, remove secret values and private details before sharing a screenshot or settings excerpt.

## Workshop prerequisites

- **Follow along in the room.** Everything you need is on the slides. The main exercises use fictional examples and require no installs, paid accounts, API keys, or coding.
- **Try it on your own setup.** Bring a laptop with a chat assistant or editor you already use. Pick one approved connector and one harmless task, such as reading a public page. Use the [fictional setup](PRACTICE.md) if you cannot access connector settings.
- **Try the optional infographic.** Use the [written connector audit](PROMPTS.md#1-audit-visible-connectors) for the core exercise. The image step requires Codex CLI and access to the OpenAI Images API model named in the deck. You can follow along with the example on screen.

## The five-minute check

![Access, evidence, and the off switch](assets/three-questions.jpg)

1. **What can it do?** Open your assistant’s connector or plugin settings. Pick one connection. Write down the account, the data it can reach, and any actions that can change, send, or delete things. If the screen leaves a gap, write **unknown** and check the provider’s settings.
2. **What actually ran?** Look at activity for one harmless task you already ran or can rehearse. Expand the tool call. Look for the action name, the request, and the result. Record where you found that evidence.
3. **Who can turn it off?** Name a person who can disable the connection. Find which service can revoke the grant or key. Write down that location and how you would confirm access stopped.

A completed example might say: “This assistant reads one public help page. I confirm the read in the chat’s expanded tool activity. The integration owner removes the connection and checks the provider grant.”

## Run the self-check

### 1. Check a connector against a real task

Use a specific job, such as reading the heading on one public webpage. **What can the connector do?** and **what did it do?** are answered in different screens.

| Where to look | What it tells you | What to do with it |
| --- | --- | --- |
| Assistant’s connector settings | Visible tools and the assistant’s approval rules | Look for actions that can write, send, run, or delete. Check whether the tool setting and current permission mode require a human click. |
| Provider account settings | The connected account and its grant, where the provider shows it | Verify which account and permissions you actually granted. |
| Activity or run history | The actions recorded for a specific run | Expand the relevant action, then inspect its request and result. |
| Provider’s key or connected-app settings | The control that can revoke access | Make sure someone on your team can reach it. |

Paste the [connector inventory prompt](PROMPTS.md#1-audit-visible-connectors) into a fresh conversation. Compare its output with the settings screen. A model can summarize the descriptions it sees. Confirm the account, provider grant, and anything it marked unknown yourself. [Where to look in your app](FIND-THE-CONTROLS.md).

Want to catch changes next week? Save a sanitized list of tool names and repeat the [before-and-after check](PROMPTS.md#3-compare-two-tool-lists). Match names as well as totals. If a tool that sends messages appeared, find out whether your workflow needs it.

For a new custom connection, use the HTTPS server address published by the provider. That address determines where the assistant sends connector requests. Check the hostname against the provider’s own documentation before connecting. [Claude’s connector guide](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) · [Custom connectors](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

### 2. Find where the key comes from

An API key is a password an app uses. A vault stores the value. The tool uses it when it runs. The service that issued it determines what it can do.

| How the assistant gets access | Where to check first | Where to stop access |
| --- | --- | --- |
| You clicked **Sign in** and approved an app | Your account’s connected apps and the assistant’s connector settings | Remove the app’s grant in the provider account |
| You pasted an **API key** | The app’s configuration or the vault supplying the key | Turn off that key in the service that issued it |
| An app gets a key from **your vault** | The vault item and the launch method the app supports | Revoke at the issuer and update any app that needs a replacement |
| A hosted job uses **its own cloud account** | The job settings and the resource it can reach | Remove unneeded access from the cloud account or stop the job |
| A hosted job needs a **fixed vendor key** | The cloud vault and the job account’s access to that specific entry | Revoke at the vendor, then update the vault only where needed |

**On your computer.** First find where the tool runs. It might be on your laptop or in a remote workspace. If your team uses 1Password, open the vault you already use, select the item the tool needs, and choose **Copy Secret Reference** from the field menu. A reference follows the form `op://<vault>/<item>/<field>`. It helps a compatible tool find the key. Use the app’s documented vault integration or launch method. Keep the actual value out of project files and shared screenshots. [1Password secret references](https://www.1password.dev/cli/secret-references) · [1Password CLI launch method](https://www.1password.dev/cli/reference/commands/run)

**On another machine.** If the service supports the job’s own cloud account, give that account access only to the resource it needs. If a separate vendor requires its own key, keep it in a cloud vault and give the job access to that specific entry. Start with your platform’s documentation. [Cloud Run job accounts](https://docs.cloud.google.com/run/docs/configuring/jobs/service-identity) · [Cloud Run job secrets](https://docs.cloud.google.com/run/docs/configuring/jobs/secrets)

**When you test.** A harmless successful read tells you the connection works. Confirm which actions the key allows in the issuing service. When replacing a key that may have leaked, turn it off first. For a planned replacement, confirm the new connection works and then retire the old key.

A hardware key such as a YubiKey protects sign-in. Active connector grants and API keys have their own off switch. [Google’s security key setup](https://support.google.com/accounts/answer/6103523)

Try the [credential audit and diagram prompts](PROMPTS.md#5-check-your-setup-without-sharing-a-key) with the [fictional laptop example](EXAMPLES.md#demo-2-where-the-key-lives).

### 3. Check what a conversation may have saved

A key typed into a chat can persist with the message. There can be other copies if someone exported the conversation, saved a local transcript, or backed it up. Check the history settings where you were working and ask which copies your team made. Locally run Claude Code is one example with documented local transcripts. [Claude Code storage and retention](https://code.claude.com/docs/en/how-claude-code-works)

If you find a real exposed key:

1. **Revoke it at the service that issued it.** If you cannot identify the issuer, use the app that used the key or your team’s incident process to identify the owner. Work from the app and key name without copying its value.
2. **Replace it where still needed.** Use a narrow permission, update the app’s approved secret storage, and validate one harmless action. Check the provider’s status or logs to confirm the old credential is disabled.
3. **Trace the saved copies.** Check the conversation, exports, shared locations, and affected repository history where applicable. Follow your team’s incident and retention process for handling those copies.

Keep the [response card](KEY-EXPOSED.md) handy. Try the [saved-chat prompt](PROMPTS.md#8-practice-with-a-fictional-saved-chat) with the [fictional excerpt](EXAMPLES.md#demo-4-a-key-in-a-saved-chat). If the key reached a public or shared Git repository, follow GitHub’s remediation guide after turning it off. [Removing sensitive data from Git history](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

## Bring it to your team

Pick one workflow and fill in these lines:

- **It can read or change** ________.
- **I check what ran in** ________.
- **This person can turn it off in these settings** ________.

Work through the [worksheet](SELF-CHECK.md) together. Give each unknown an owner and a next check. Repeat when you add a connector, change a service account, or allow a new action.

## What’s in the kit

- [Full workshop slides (PDF)](assets/workshop-slides.pdf), including the [skill-safety bonus](SKILLS.md), optional payment example, and the [OWASP appendix](OWASP.md).

- [Copy-and-paste prompts](PROMPTS.md) for the connector audit, Codex CLI image follow-up, before-and-after comparison, credential map, permission check, and saved chat. Includes the optional payment example.
- [Demo inputs and worked answers](EXAMPLES.md) so you can practice without access to the presenter’s workspace.
- [Self-check worksheet](SELF-CHECK.md) for one real workflow. Keep the completed copy in your own approved workspace.

## Contact

**Mark Kashef**, founder of [Prompt Advisers](https://www.promptadvisers.com/)

<p>
  <a href="https://www.promptadvisers.com/training"><img src="assets/prompt-advisers/team-training.png" width="172" height="44" alt="Team training at Prompt Advisers"></a>
  <a href="https://www.promptadvisers.com/consulting"><img src="assets/prompt-advisers/ai-consulting.png" width="172" height="44" alt="AI consulting at Prompt Advisers"></a>
  <a href="https://www.promptadvisers.com/security"><img src="assets/prompt-advisers/security-reviews.png" width="172" height="44" alt="Security reviews at Prompt Advisers"></a>
  <a href="https://www.promptadvisers.com/contact"><img src="assets/prompt-advisers/contact.png" width="172" height="44" alt="Contact the team at Prompt Advisers"></a>
</p>

[mark@promptadvisers.com](mailto:mark@promptadvisers.com)

You’re welcome to copy and adapt the prompts for your own work. If you send a question or file, leave out keys, client data, and screenshots of private accounts.

[Try Lockpick](https://lockpick.app/) on a site, repository, or skill you’re authorized to review.
