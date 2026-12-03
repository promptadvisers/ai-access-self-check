# A key was exposed. What now?

[Download the one-page card](assets/key-exposed-response-card.pdf)

The person or service that **issued** the key can stop it. Closing a chat, removing an app from your sidebar, or deleting a line of text cannot establish that the credential stopped working.

## The first actions

1. **Locate the issuer.** Check the app, label, or vault item associated with the key. Work from the name and location without copying the value. If you cannot identify the owner, tell your security or platform contact where it was found and when.
2. **Revoke the affected access.** Use the provider’s credential or grant settings, or have the owner do it. For a live shared workflow, notify its owner promptly so they can contain the exposure and coordinate recovery.
3. **Verify with the provider.** Look for the grant or key to be absent, disabled, or marked revoked. Record the time and the affected app without pasting the value. Ask the owner to review access logs for unexpected use when available.
4. **Replace only where needed.** Use the approved secret store and grant the smallest permission that works. With the replacement, test one harmless action. Confirm the expected scope separately in provider settings.
5. **Find and handle copies.** Check the chat, exports, shared files, logs, and repository history where applicable. Follow your team’s incident and retention process. Preserve evidence the team needs.

## Choose the right off switch

| What appeared | Start here |
| --- | --- |
| API key or personal access token | The issuing service’s API key or token settings |
| App authorization or OAuth grant | The connected provider’s app authorization page |
| Website password | The account’s password and session controls. Ask the account owner to review sessions and recovery settings. |
| Cloud job permission | The cloud console for the job’s identity and relevant resources. For a vendor key, go to the vendor as well. |
| You cannot tell what it is | The app or system owner and the incident channel. Share a redacted description and the location. |

If the secret was committed to Git, handle revocation first. Coordinate any history cleanup with the repository owner. [GitHub’s official remediation guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

## Copy this into your internal incident channel

```text
What I found: [key type or unknown, value omitted]
Where and when: [chat, export, file, or commit location and timestamp]
Issuer and affected workflow: [name or unknown]
Containment: [who is revoking it, status, time]
Confirmation: [provider evidence or pending]
Potential copies: [locations, no secret values]
Owner and next check: [name and deadline]
```

Use the [fictional saved-chat example](EXAMPLES.md#demo-4-a-key-in-a-saved-chat) to practice the sequence. Keep real incident details in your organization’s approved channels.

[Return to the kit](README.md)
