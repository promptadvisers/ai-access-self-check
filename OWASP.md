# The OWASP appendix in plain English

[Open the workshop slides (PDF)](assets/workshop-slides.pdf). The OWASP appendix starts on printed slide 78 (PDF page 80).

OWASP is the Open Worldwide Application Security Project. These are workshop applications of selected recommendations from its 2026 guides. Pick one assistant you already use and work through the questions with its owner. The source links go to the original recommendations. [OWASP’s 2026 agent guide](https://genai.owasp.org/top-10-for-agentic-applications-2026/) · [OWASP’s 2026 language model guide](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/README.md)

## Treat a document as something to read

A webpage, email, or file may contain instructions that would change the task you assigned. If the job is reading a page, keep the tool read-only and stop if the assistant tries to send data or change the task. Use the tool’s access controls so safety does not depend on the model catching every bad instruction. [ASI01 Agent Goal Hijack](https://genai.owasp.org/agentic-applications-2026/asi01-agent-goal-hijack/) · [LLM01 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/)

## Give the assistant only the access it needs

Start with the smallest set of files and actions. Use a separate account for the job where supported, with access that expires when you can. Put human approval for consequential actions in the app or service so the person sees the proposed action, target, and data before it happens. For an assistant that drafts email, you can leave actual sending with the person who owns the mailbox. [ASI03 Identity and Privilege Abuse](https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/) · [LLM03 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)

## Keep keys out of chats and logs

Share only the data the job needs. Keep key values in an approved vault and use fictional values for demonstrations. Check who can see conversation history, tool requests, results, and exports. If a key was shared, follow the [exposed-key response card](KEY-EXPOSED.md). [LLM02 Sensitive Information Disclosure](https://genai.owasp.org/llm2026/llm022026-sensitive-information-disclosure/)

## Check who made the connector

Follow the link from the publisher’s documentation. Verify who runs the server and what access the connector asks for. Keep an approved list and revisit it when the publisher, tools, or permissions change. For example, if a connector adds Send, ask whether the existing workflow needs it before expanding access. [ASI04 Agentic Supply Chain Vulnerabilities](https://genai.owasp.org/agentic-applications-2026/asi04-agentic-supply-chain-vulnerabilities/)

## Give someone a real off switch

Keep a record of what ran and keep secret values out of that record. Name the person who can stop a current run, pause future runs, and revoke the provider’s access. Test the stop in a demo workflow. For unattended jobs, set limits that pause repeated or unexpected actions. Use the platform and provider status to verify that each control did its job. [ASI10 Rogue Agents](https://genai.owasp.org/agentic-applications-2026/asi10-rogue-agents/) · [ASI08 Cascading Failures](https://genai.owasp.org/agentic-applications-2026/asi08-cascading-failures/)

Record the answers in the [one-workflow worksheet](SELF-CHECK.md). Use the [fictional practice exercise](PRACTICE.md) if you want to try the checks before opening settings on a real account.

[Return to the kit](README.md)
