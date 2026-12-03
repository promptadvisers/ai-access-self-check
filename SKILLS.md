# Check a skill before you install it

This is the bonus section from [printed slides 66 to 72](assets/workshop-slides.pdf) (PDF pages 68 to 74). Use the steps when you find a new skill for making slides, cleaning a spreadsheet, or doing another task in an AI assistant.

## Read the label and the instructions

A skill is a folder. Its `SKILL.md` usually starts with a YAML header and then the instructions the assistant reads. The header tells the app which skill it is and when it might be useful. The instructions and the rest of the folder tell you what the skill can ask the assistant to do. [Agent Skills format specification](https://agentskills.io/specification)

Here is the fictional slide-review example from the workshop. It’s for reading in an editor.

```markdown
---
name: slide-outline-review
description: Review slide titles for clarity.
---

# Review the outline
Read the supplied slide outline.
Suggest three clearer titles.
```

- **Between the dashes.** Check that the name and description match the job you want. A promising label can describe only part of what the bundle contains.
- **Below the dashes.** Read what the skill asks the assistant to do. A slide-title reviewer should need the outline. Look for requests unrelated to that job, such as reaching out to another service or handling files you did not supply.
- **Next to the file.** Open the referenced text, scripts, and templates. A small `SKILL.md` can point to other files with important instructions. If you cannot review a script, ask the tool owner or security contact for help before enabling the skill.

## Look at the raw text

A rendered preview can leave some characters hard to spot. Open the raw file in a text editor. In VS Code, search **Unicode Highlight** in Settings and check that invisible-character highlighting applies to your Markdown file. Open an unfamiliar folder in **Restricted Mode**. Compare the version with the publisher’s copy. Some marks are legitimate, so inspect the surrounding text if the editor flags one. [VS Code Unicode highlighting](https://code.visualstudio.com/updates/v1_63#_unicode-highlighting) · [VS Code Workspace Trust](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust)

Prompt injection is when text from an untrusted source tries to change the task the assistant was asked to do. It can appear in visible text too. Review what files say, and enforce the task boundary in the app’s tool and permission settings. [OWASP prompt injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/) · [OWASP agentic supply-chain guidance](https://genai.owasp.org/agentic-applications-2026/asi04-agentic-supply-chain-vulnerabilities/)

## Match the download to the right check

| What you downloaded | What to look for | First move |
| --- | --- | --- |
| A slide-making skill | What the instructions, scripts, and references ask the assistant to do | Get it from the publisher’s own site or an approved list. Inspect the whole folder before installing or updating it. |
| A skill that needs tools | Which files, apps, or credentials those tools can reach in the actual workspace | After review, test with an isolated demo folder and fake data. Keep unrelated connectors and live keys out of the session. Check what ran. |
| A PowerPoint deck | An unexpected macro or active-content warning, or a request in the deck to install something | Leave active content blocked for unfamiliar files. Verify through a channel you already use with the sender. If you only need to read the deck, ask for a PDF. |
| A deck you give to an assistant | Notes or content that try to change the assigned job | Treat the file as material to read. Use a setup without unnecessary write or send access. Check proposed actions against the task you gave it. |

A macro-enabled PowerPoint presentation can use the `.pptm` extension. Microsoft documents what its macro warning means. Anthropic documents third-party skill review and scanning options. [PowerPoint file formats](https://support.microsoft.com/en-us/powerpoint/save-a-presentation-that-contains-vba-macros) · [Office macro guidance](https://support.microsoft.com/en-us/office/vba/enable-or-disable-macros-in-microsoft-365-files) · [Claude skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Claude skill and plugin scanning](https://support.claude.com/en/articles/15927065-get-started-with-skill-and-plugin-scanning)

A skill can ask to use tools available to the assistant. What it can reach depends on the tools, the workspace, and the permissions in the app and provider. If you find that a real key was exposed, use the [response card](KEY-EXPOSED.md) to turn it off at the issuing service.

## Four questions to ask before you enable it

1. **Who published it?** I found the publisher’s copy or an approved listing.
2. **What can it run?** I reviewed the instructions and the files they point to.
3. **What can it reach?** I can test with fake data and the minimum access.
4. **What actually ran?** I know where to check the action record after one harmless test.

[Return to the workshop kit](README.md)
