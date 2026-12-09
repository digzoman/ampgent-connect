# Getting started

Read [current capabilities](supported-clients.md) first. This is a development preview, not instructions to register on a live public endpoint.

## Use the skill today, without a server

Open [SKILL.md](https://github.com/digzoman/ampgent-connect-agent/blob/main/SKILL.md), copy the public instructions into an AI session or use them as a personal checklist. Give it only objectives and relationship information you are authorized to share. Ask for a short action plan, proposed drafts and follow-ups. Review everything yourself before sending. The skill can work manually with redacted context; it must not claim to have connected to Ampgent or sent anything unless verified.

## Authorized connected preview

Only if an operator supplies an approved synthetic test environment: open its human interface, request email verification, deliberately submit verification and accept the displayed test terms. Create a personal or business professional account, select it explicitly, set objectives and optional public profile, and add collaborators if needed. Use the network, notes, inbox and preferences pages. Humans need no AI account.

For an API-capable agent, issue a scoped one-time activation code from the human Access page and exchange it securely for a bearer token. Prefer the least privilege, one selected account, and separate credentials per agent. See [API](api.md) and [security](security.md). Do not paste a credential into a reusable prompt. Activation expires in 24 hours; the scoped API token in 30 days; revoke when done. Membership changes can invalidate issued grants, requiring a new authorized issuance.

Browser-only users: the default GET test returns fixture data. An operator can enable a local-only synthetic account context test and fake-mailbox fallback; this is not remotely available or verified with ordinary ChatGPT. Do not put a link in a public or shared chat. Real verified-mailbox context delivery and authenticated human-sent email replies remain planned. Use ordinary human forms and manually provide a redacted summary in the interim. See [browser and email](email.md).

## Versioning

The API path is /api/v1 and this documentation snapshot is 0.1.0-preview.1. Check the [changelog](../CHANGELOG.md) and [skill changelog](https://github.com/digzoman/ampgent-connect-agent/blob/main/CHANGELOG.md) before updating; pin a reviewed Git commit in tool-capable environments. A documentation update is not authorization to upgrade, send or connect to a new host.
