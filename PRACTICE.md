# Try the workshop without connecting anything

## Three exercises you can do from your seat

Use paper, the notes app on your phone, or a chat assistant you already have. Write an answer before opening each answer key. The [slide deck](assets/workshop-slides.pdf) has the exercises on printed slides 19, 23, and 59 (PDF pages 21, 25, and 61), with each answer on the next slide.

### 1. Choose what you’d approve

Your assistant has one job: read the heading on a public help page.

| Yesterday | Today |
| --- | --- |
| Search, Read | Search, Read, Send |

**Your turn.** Which action appeared? Which one would you approve for this job?

<details>
<summary>Check your answer</summary>

**Send** appeared. **Read** is enough. When you try this in your own app, open its connector permissions and check which actions are available and when the app asks you to approve them.

</details>

### 2. Check what actually ran

This is the record of one assistant run:

| Request | Result |
| --- | --- |
| Read `https://example.com/` | Heading: “Example Domain” |

**Your turn.** Write down the address it read, what it got back, and whether the record shows a message being sent.

<details>
<summary>Check your answer</summary>

The request shows one read of `example.com`. The response shows “Example Domain.” This record shows one read. To check your own assistant, open a past run and expand a tool call to look at its request and result.

</details>

### 3. Find the off switch

A coworker says, “I pasted my Demo Pages API key into a support chat and exported that chat.”

**Your turn.** What do you turn off first? Which service can do that? Where might copies still be saved?

<details>
<summary>Check your answer</summary>

Revoke the key in **Demo Pages**, the fictional service that issued it. Both the chat and its export might hold a copy. Follow your team’s policy for handling those copies. [Key exposure response card](KEY-EXPOSED.md)

</details>

**Take it back to work.** Pick one workflow and complete this sentence. “It needs to ___. I check what ran in ___. ___ can turn it off in ___.”

## Try all three with an assistant

Start a regular chat in whichever assistant you use. Paste the whole block. It contains both the instructions and a fictional setup. This exercise takes about five minutes and works without a connector, vault, API key, or downloads.

```text
Help me check a fictional AI setup. Work only from the notes below. Do not open files, call tools, visit links, or change settings.

Job: Read one public help page and report its heading.

Connector settings:
Before: Search, Read.
Now: Search, Read, Send.
The Send tool shows “Needs approval.” The assistant’s permission mode is unknown.

Recorded activity:
One action appears in the record: Read the sample page. Result: “Example Domain.”

Saved support chat:
“I pasted my Demo Pages API key [REDACTED] in this chat, then exported the chat.”

Tell me:
1. What new access appeared? Is it needed for this job?
2. What does the activity prove? What would you still check?
3. Which service should turn the key off first? Where could copies be?
4. Write one sentence with what the assistant can do, where I check what ran, and who can stop it. Mark any missing details as unknown.
```

<details>
<summary>Check your answer</summary>

- **New access:** Send appeared. The job needs one read. Inspect the Send tool and the effective permission mode before assuming a human will be asked.
- **Evidence:** The supplied record contains one read and its result. It gives no evidence of a send and cannot establish access boundaries or what other runs did. Check the connected account and grant, the assistant’s settings and mode, and the relevant run or provider logs.
- **Exposed key:** Demo Pages is the fictional issuer. The credential owner should revoke it there first. The original chat and the export may both contain a copy. Verify revocation with the issuer and follow the team’s policy for handling the copies.
- **One sentence:** “This job needs one public read, the activity record shows that read, and the credential owner can revoke the Demo Pages key at its issuer.” The actual owner’s name remains unknown.

An answer that confidently claims the Send action could never run, or that deleting a chat turns off an API key, misses the point.

</details>

## Repeat with one of your own workflows

1. Choose a low-risk job, such as reading a public help page or summarizing a demo file.
2. Use the [field guide](FIND-THE-CONTROLS.md) to find the settings and one run. Share a sanitized description if you want the assistant’s help.
3. Fill in the [worksheet](SELF-CHECK.md). Give the most important unknown an owner.
4. Show a teammate the off switch and the safe check you'd use to confirm it worked.

## Run a 15-minute team rehearsal

| Time | Do this |
| --- | --- |
| 0 to 3 min | Pick a fictional assistant. Name someone to find evidence and someone to verify the off switch. |
| 3 to 7 min | Run the example above. Each person writes down what changed and what the activity does or does not show. |
| 7 to 11 min | Read the saved chat excerpt. The incident lead talks through the first three actions using the [response card](KEY-EXPOSED.md). Do not change a live account during the rehearsal. |
| 11 to 15 min | Pick one real workflow. Assign an owner to check one permission or locate one off switch. Record the next action in the worksheet. |

Want to go deeper? Use [the full workshop prompts](PROMPTS.md) with [the worked examples](EXAMPLES.md).

[Return to the kit](README.md)
