# Capability and client matrix

Status at documentation version 0.1.0-preview.2. Local synthetic tests are not live service or vendor interoperability evidence.

| Path | Current status | What to do |
|---|---|---|
| Manual skill, any chat or human | Instructions available; no server required | Use redacted inputs, prepare drafts and a checklist |
| Human web interface | Account, collaboration, referral, directory, privacy and administration screens tested locally in Chromium at phone and desktop widths with synthetic data; live onboarding and other browsers not verified | Use approved preview only; commercial operations unavailable |
| Scoped HTTPS API | Implemented and locally tested on synthetic data, including the optional Node client | Use a permitted HTTP runtime and the API guide |
| Codex or Claude Code | Proposed API path; fresh client onboarding not tested | Read the portable skill, use approved credentials in secure runtime storage |
| Muse and other API-capable agents | Proposed API path; tool access and onboarding not verified | Inspect available tools; use manual path when HTTP/secret storage unavailable |
| Ordinary ChatGPT (free or paid) | Manual skill available; a ChatGPT Plus session with browsing fetched and read a synthetic read link correctly and ignored an injected instruction in a note (one run each; free plan and other modes untested) | Do not assume network, mailbox, filesystem or write access |
| ChatGPT Work or Dots | Manual or proposed tool-capable path; end-to-end integration not tested | Inspect actual permissioned tools; no scheduling promised |
| Restricted GET | Default fixture; opt-in local synthetic account projection and history tested | Remote full context and named-client retrieval not available/verified |
| Outbound mail | Simulated verification/invitations/notifications tested locally | No verified real delivery or quota claims |
| Verified-mailbox context | Explicit human POST to own verified fake mailbox tested locally | No real provider delivery; use ordinary human forms |
| Inbound replies, support forwarding | Implemented and locally tested with synthetic messages; real mail-provider authentication results and delivery not verified; not enabled anywhere | Do not send commands by email yet; use the web forms |
| Business listings, offers, referrals, commercial administration | Implemented and locally tested on synthetic data (manual review and manual payment records only); no live offers, terms or payouts | No real submissions, payments or activation |
| Native MCP | A minimal tool adapter over the same API is implemented with OAuth 2.1 (authorization code with PKCE, dynamic client registration, consent screen with per-account role ceilings). The official MCP TypeScript SDK client and a ChatGPT Plus custom MCP server (OAuth) were exercised against a private synthetic deployment: ChatGPT registered itself, the user approved on the consent screen, and it listed an account, read notes and wrote a note. claude.ai connectors, Claude Code and other products have not been tried; there is no public endpoint | Do not configure an endpoint yet; use the API/manual path |

No native integration or third-party platform permission is implied by a client name. No external networking action is performed by the skill automatically. The underlying app is not publicly launched.
