# Atriomail for Claude

Run your Atriomail email hosting from Claude. The plugin connects Claude to your Atriomail
reseller account and adds four skills for the jobs resellers do most.

## What it adds

**The Atriomail connector.** Claude can read your customers, domains, DNS, mailboxes,
forwarders and email protection, and, if you allow it when you sign in, create, change and
delete them. Claude never sees a password: a new one comes as a link that opens once. Anything
billed states its price first.

**Skills:**

| Skill | Use it to | Try saying |
|---|---|---|
| set-up-client | Set up a new client from scratch: customer, domain, DNS records, mailboxes, forwarders and a handover note | "Set up Acme Ltd with acme-client.com and mailboxes for jane and tom" |
| fix-domain-dns | Find which domains have DNS problems and exactly which records to add | "Which of my domains have DNS problems?" |
| trace-missing-email | Find out what happened to an email that did not arrive, and why | "Why didn't the email from john@example.com reach info@acme-client.com yesterday?" |
| protect-domain-email | Take a domain from no protection to a strict DMARC policy without losing real mail | "Set up DMARC for acme-client.com" |

## Requirements

- An Atriomail reseller account billed directly by Atriomail. A reseller's client accounts
  cannot connect.
- Two-step verification set up on that account, as every Atriomail panel account must have.

## Install

In Claude Code:

```
/plugin marketplace add filipziger/atriomail-claude-plugin
/plugin install atriomail@atriomail
```

In the Claude desktop app or claude.ai: open **Customize, Plugins**, choose **Add marketplace**
and enter `filipziger/atriomail-claude-plugin`.

## Connect

The first time a skill needs Atriomail, sign in:

- **Claude Code:** run `/mcp`, choose **atriomail**, and sign in with your Atriomail account.
- **Claude desktop app:** follow the sign-in prompt for the Atriomail connector.

At sign-in you choose **Read only** (look things up, change nothing) or **Read and change**
(also create, change and delete when you ask in a chat). To disconnect, open **Settings,
Connected apps** in the Atriomail panel.

If you have also added Atriomail as a connector in claude.ai, the skills work with either.

## Help

- Help article: https://system.atriomail.com/kb/advanced-features/connect-claude
- Privacy policy: https://atriomail.com/privacy-policy/
- Support: support@atriomail.com
