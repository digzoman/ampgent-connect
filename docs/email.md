# Browser capability and email interaction

## Current synthetic GET test

A human with permission can deliberately issue a link from Access, with a label and explicit sharing consent. Owner or collaborator, and observer only if the owner enabled link issuance. Link is read-only, expires absolutely after 36 hours, at most three active labels; renewal of the same label revokes the previous link. Revoke in Access. Anyone who holds the link may read its authorized projection while valid. Shared chats, browser history, scanners, logs and AI retention may expose it or copies. Never put a real private link into a shared conversation, reusable prompt or public issue.

Example shape only (operator origin, placeholder token):

    GET /view/context?auth-token=REDACTED&section=requests&limit=1

Default endpoint returns synthetic fixtures only. Supported sections all, requests, notes; limit 1–3. Optional temp-auth-token is an alias, not an additional token; duplicate keys, both aliases, unknown filters and unsafe queries are rejected. GET never sends email or changes business state. No private body in the URL. Ordinary ChatGPT retrieval, free or paid, is not verified. Do not claim access from an attempted fetch. An operator-enabled local-only synthetic account preview now uses the shared account context renderer, with sections all/notes/requests/activities/teams/connections, limit 1–100, a returned account-bound cursor for one section, format html/text/json, and redacted issuer access history. A fixture-only link cannot expand when the preview is enabled; a fresh consented link is required. Full lawful remote context, real provider delivery and external retrieval remain unverified/unavailable. Use authenticated API or human web form for actual synthetic account data.

## Email paths

Locally simulated verification links/codes, registration/member invitations and minimal notification emails are implemented. Actual provider delivery and alignment are unverified. Check your approved test mailbox; do not assume any public mailbox currently works. A login link GET is scanner-safe; deliberate verification POST creates a session. Routine digests contain new updates only; important/targeted updates may be sent earlier where preferences and quota allow.

A human can deliberately request bounded local synthetic context to their own verified fake mailbox in the operator-enabled local preview. Real verified-mailbox delivery is not implemented for remote use. **Implemented locally, not enabled anywhere:** authenticated replies to an existing request, optional note append, LINK renewal to your own verified mailbox, and support forwarding. They depend on the mail provider supplying a trustworthy DMARC result; without it every reply is silently ignored. Tokens are issued only inside our own emails and link responses. Do not send commands to an email address or invent token formats. Planned design requires verified From, trustworthy provider authentication, purpose-bound token, expiry, current account rights and dedupe; forwarded or spoofed mail cannot grant authorization. Use human web forms today. No ordinary ChatGPT email-send capability is assumed; manually drafting text is distinct from sending. MCP is not implemented, and no endpoint is published.

## Email commands (synthetic preview; verified on a private deployment with Gmail only)
An assistant that can only send mail (no MCP) can act for you with the account's email command credential. The human issues the credential in the signed-in Access screen; it is collaborator-level for that account, lasts 90 days, is shown once and never emailed, and can be revoked at any time.

Send plain text from your verified address to `reply@connect.ampgent.com`:

- Subject: `AMPGENT COMMAND <NAME> [ac:<command credential>]` (angle brackets are placeholders).
- Body: zero or more lines of the form `key="JSON string"`, for example `body="Met Dana at the summit"`. Mail clients often hard-wrap long lines; a wrapped line is rejoined, and a blank trailing line is ignored. Blank lines inside a command and unquoted values are rejected.
- Send `HELP` for the current command list. Results and receipts go only to your verified mailbox, never to another address. Command mail that fails any check is dropped silently.
- Send as plain text. Some mail connectors default to HTML; turn that off.

Verified live: HELP, NOTE, LINK (needs `label` and `consent_confirmed="true"`), revocation cutoff. While real-account disclosure is disabled, read commands such as CONTEXT and TASKS return `disabled`. The credential is not an API token, session or browsing link. Revoking it stops future commands; copies of old mail are not erased.
