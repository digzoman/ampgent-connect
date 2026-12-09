# Browser capability and email interaction

## Current synthetic GET test

A human with permission can deliberately issue a link from Access, with a label and explicit sharing consent. Owner or collaborator, and observer only if the owner enabled link issuance. Link is read-only, expires absolutely after 36 hours, at most three active labels; renewal of the same label revokes the previous link. Revoke in Access. Anyone who holds the link may read its authorized projection while valid. Shared chats, browser history, scanners, logs and AI retention may expose it or copies. Never put a real private link into a shared conversation, reusable prompt or public issue.

Example shape only (operator origin, placeholder token):

    GET /view/context?auth-token=REDACTED&section=requests&limit=1

Current endpoint returns synthetic fixtures only. Supported sections all, requests, notes; limit 1–3. Optional temp-auth-token is an alias, not an additional token; duplicate keys, both aliases, unknown filters and unsafe queries are rejected. GET never sends email or changes business state. No private body in the URL. Ordinary ChatGPT retrieval, free or paid, is not verified. Do not claim access from an attempted fetch. Full authorized lawful context, access history and safe cursor retrieval remain planned. Use authenticated API or human web form for actual synthetic account data.

## Email paths

Locally simulated verification links/codes, registration/member invitations and minimal notification emails are implemented. Actual provider delivery and alignment are unverified. Check your approved test mailbox; do not assume any public mailbox currently works. A login link GET is scanner-safe; deliberate verification POST creates a session. Routine digests contain new updates only; important/targeted updates may be sent earlier where preferences and quota allow.

**Not implemented:** verified-mailbox context on authorized request, authenticated human-sent replies to an existing thread, note reply, LINK renewal and support forwarding. Do not send commands to an email address or invent token formats. Planned design requires verified From, trustworthy provider authentication, purpose-bound token, expiry, current account rights and dedupe; forwarded or spoofed mail cannot grant authorization. Use human web forms today. No ordinary ChatGPT email-send capability is assumed; manually drafting text is distinct from sending. MCP is not implemented, and no endpoint is published.
