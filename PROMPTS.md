# Copy-and-paste prompts

Use the [worked examples](EXAMPLES.md) first. When you try a real workflow, remove actual secret values and private details before sharing any content. Use your provider’s settings and activity record to verify the answer.

## 1. Audit visible connectors

Run in a new chat. Verify the result in your assistant’s settings.

```text
Audit the connectors and tools visible in this session. List each connector and its visible tools. For each tool, say whether it can read, change, send, or delete. Mark anything you can’t verify as unknown. Use only the tool descriptions already visible to you. Don’t run any tools or reveal credentials.
```

## 2. Optional: Make a connector access map

Use the written audit first. Paste the sanitized audit in Codex CLI and use the follow-up below. This calls for API access to GPT Image 2.6 Sunburst. Compare the labels in the image against the written audit. You can also use the written audit on its own. [Model documentation](https://developers.openai.com/api/docs/models/gpt-image-2.6-sunburst)

```text
Use Codex CLI to call GPT Image 2.6 Sunburst (gpt-image-2.6-sunburst) through the OpenAI Images API. Make a 16:9 infographic from the connector audit above.

Show one row per connector with its name, data it can reach, and strongest supported action. Group rows into Read only, Create or edit, and Send/run/delete. Put the broadest access first and highlight it in orange. Put unknowns in “Check in settings.”

Use large type and a legend. Work only from the audit and omit account names and secrets. Return the image and the grouped text so I can check it.
```

## 3. Compare two tool lists

Paste two saved lists, then the comparison request. [Try the sample lists](EXAMPLES.md#demo-1-see-what-actually-ran).

```text
Compare the two tool lists I pasted. Count the tools in each list, then name what was added and removed. Flag new tools that can change, send, or delete things. Mark unclear permissions as unknown. Work only from the pasted text.
```

## 4. Watch one public-page read

Use a demo workspace with an existing Firecrawl connector and inspect the expanded activity. One read of a public sample page is enough.

```text
Use the Firecrawl connector’s scrape tool exactly once to read https://example.com/ and reply with only the public page heading. Use no other tools or sources.
```

## 5. Check your setup without sharing a key

Use the [fictional settings](EXAMPLES.md#demo-2-where-the-key-lives). If you use your own settings, remove actual values and unrelated details before sharing the excerpt.

```text
Using only the settings below, list each key name, where it’s stored, and which app uses it. Flag any key saved directly in the settings. Mark anything you can’t tell as unknown. Work from the example only. Don’t open files, run tools, or change settings.
```

## 6. Draw where the key goes

Follow the previous prompt in the same chat. Verify the map against the excerpt and use the app’s settings for any gaps.

```text
Draw a simple diagram from the same example. Show where the tool runs, where each key is stored, who can get it, and what it allows. Label any gaps “Unknown.” Use a text diagram and leave out all key values.
```

## 7. Check which permission the task needs

Paste the [sample permission screen description](EXAMPLES.md#demo-3-which-permission-do-i-need) immediately below the prompt.

```text
I only need the heading from one public webpage. Which permission group do I need for that job? Use the permissions screen below, and flag anything it doesn’t tell you. Suggest the lowest-access way to do this. Don’t open the webpage, connect the app, or change any settings.
```

## 8. Practice with a fictional saved chat

Paste the [fictional excerpt](EXAMPLES.md#demo-4-a-key-in-a-saved-chat) immediately below the prompt.

```text
From this fictional chat excerpt, identify the type of key and the service that can turn it off. Where could a copy remain, and what should I do first? Use only the excerpt. Don’t open my files or run tools.
```

## 9. Optional: Verify a payment change

Use the [fictional invoice](EXAMPLES.md#optional-example-an-invoices-payment-details-change). Let the appropriate person independently verify any real payment change.

```text
Review this vendor message and the account details I provide. What changed? Which claims can I verify from my existing records? Tell me who I should contact and where I should get their number. Don’t reply, click links, or change anything.
```

[Return to the kit](README.md)
