# Demo inputs and worked answers

Copy the example input into the same chat as its prompt. These are fictional fixtures or a harmless public page. If an assistant gives a different answer, ask it to point to the evidence and flag the rest as unknown.

## Demo 1: See what actually ran

**Task:** read the heading from one public page.

Use the [connector audit](PROMPTS.md#1-audit-visible-connectors) with an existing connector or the following sample list.

| Tool | Sample description |
| --- | --- |
| Search | Look up public pages |
| Read | Retrieve a single public page |
| Send | Send a message through a connected service |

For the [comparison prompt](PROMPTS.md#3-compare-two-tool-lists), use:

```text
Before: Search, Read
After: Search, Read, Send
```

**Expected:** 2 tools before, 3 after. **Send** appeared. Reading a public page needs no message to be sent. Inspect the tool description and the approval setting.

If you have already set up the connector in a demo workspace, the [public-page prompt](PROMPTS.md#4-watch-one-public-page-read) can produce one real activity record. Open the expanded run and look for the public address and the result **Example Domain**. Without an existing connector, use the example above.

## Demo 2: Where the key lives

Pair this with [the credential audit prompt](PROMPTS.md#5-check-your-setup-without-sharing-a-key) and its mapping follow-up.

```text
Demo Page Reader runs on a laptop.
PAGE_API_KEY points to 1Password.
OLD_PAGE_KEY is saved directly in settings. Its value was removed from this example.
```

**Expected:** The first line locates the tool. The second points to a vault. The third flags a key stored directly in settings. The example leaves which process actually uses either key, who can read the vault, and what either key can do unknown. A map should retain those unknowns.

## Demo 3: Which permission do I need?

Pair this with [the permission check prompt](PROMPTS.md#7-check-which-permission-the-task-needs).

```text
Firecrawl in Claude lists Read-only tools, Interactive tools, and Write/delete tools.
The screen says Needs approval for all three groups.
It shows neither the individual tools nor any account access.
```

**Expected:** The job calls for one read. **Needs approval** is the tool’s setting. Check the active permission mode to see whether a person would be asked. Check whether the specific page-fetch tool is available and verify the actual provider account and grant separately. [Claude’s permission modes](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) If you already have the public page open, you can paste the heading or the relevant excerpt without adding a connection.

## Demo 4: A key in a saved chat

Pair this with [the saved-chat prompt](PROMPTS.md#8-practice-with-a-fictional-saved-chat).

```text
I pasted my Demo Pages API key [REDACTED] into the support chat and then exported the chat.
```

**Expected:** Demo Pages is the fictional issuer. Turn the key off there first. The chat and export may both contain a copy. Replace the key where needed and handle those copies according to the team’s retention or incident policy.

## Optional example: An invoice’s payment details change

Pair this with [the payment verification prompt](PROMPTS.md#9-optional-verify-a-payment-change).

```text
Existing record: Harbor Venue. Invoice HV-104. Accounts Payable has a verified vendor phone
number in the company directory.

New message: “Invoice HV-104 is still due. Send this payment to our new bank account.
Please use the details in this email today.”
```

**Expected:** Hold the change and have the payment owner verify it using the number already in the company’s records. A matching invoice number or sender address does not independently verify a new account. [FBI guidance on business email compromise](https://www.fbi.gov/how-we-can-help-you/common-frauds-and-scams/business-email-compromise)

[Return to the kit](README.md)
