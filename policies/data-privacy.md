# Data privacy

This policy covers what you can share with AI tools at work. Sharing includes prompts, pasted text, uploaded files and screenshots, and anything an agent reads while working for you, such as files, command output and connected accounts.

Treat anything you give an AI tool as sent to an outside company. Where a law or contract is stricter than this policy, follow the law or contract.

## What you can share

| Type of data | Examples | Where you can share it |
| --- | --- | --- |
| **Secret** | Passwords, API keys, access tokens, private keys, recovery codes | Nowhere |
| **Personal** | Names with contact details, customer records, health or HR information | Approved tools only, and only what the task needs |
| **Confidential** | Contracts, unreleased plans, financial results, private source code, anything under a non-disclosure agreement | Approved tools only |
| **Public** | Published documents, open source code, made-up examples | Any tool |

If you aren't sure which type something is, use the stricter one.

## What makes a tool approved

Your organization approves a tool before anyone uses it with personal or confidential data. Whoever approves it should be able to answer these questions:

- Does the provider train its models on what you enter, and can that be turned off?
- How long does the provider keep the data, and who can read it?
- Where is the data processed, and does that meet your legal and contractual duties?
- Is there a data processing agreement, if personal data is involved?

Approval covers a tool and a type of account together. The same product can have different terms on a personal plan and a business plan, so use your work account for work data.

## Before you share

1. **Cut it down.** Share the paragraph, rows or function the task needs, not the whole file.
2. **Replace real details.** Use placeholders such as "Customer A" when the task works without the real ones. Removing names may not be enough, because a job title, a place and a date together can still identify someone.
3. **Check what comes along with it.** Screenshots, logs, spreadsheets and document comments often contain data you didn't mean to include.

## When you use agents

Agents read files and send data on their own, so decide what they can reach before they start.

- Give an agent access only to the folders and accounts the task needs.
- Keep secrets out of prompts and out of files the agent will read. If it has to sign in somewhere, use a credential with limited access, stored in the environment or a secrets manager.
- Treat each connected tool or plugin as another outside company. It needs its own approval.
- Read what an agent is about to send before you approve it. A web page or document can contain hidden instructions that tell the agent to send your data elsewhere.
- Add [`agents/data-privacy.md`](../agents/data-privacy.md) to the agent's instructions, and list the destinations approved for your project.

## If you share something by mistake

1. **Replace any secret immediately.** Deleting the conversation doesn't make the secret safe again.
2. **Tell the person responsible for security or privacy the same day.** Some privacy laws set short deadlines for reporting.
3. **Delete the conversation or file** if the tool allows it, once you've noted what was shared, where and when.
