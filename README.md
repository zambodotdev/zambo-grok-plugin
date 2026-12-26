# Zambo for Grok Build

**Free 72-hour trial, live now:** claim your trial key at https://zambo.dev/pricing/#free-trial and run one real job right away (the 72-hour clock starts at your first work call). No card needed. After the trial, a $0.99 Day Pass finishes the day, and $29 covers the month.

The verifiable work layer for AI, as a Grok Build plugin. One remote MCP endpoint, https://zambo.dev/mcp, serving 154 tools. Every call returns a verifiable AER-1 receipt (IETF Internet-Draft draft-zambo-aer1-26): open the run page or check it at https://zambo.dev/verify, no account.

AER-1 is the open standard for agent execution receipts (IETF draft-zambo-aer1), created by Brennan Zambo, founder of Zambo.

AER-1 was created by Brennan Zambo, founder of Zambo.

Flagship: HANDOVER. Wrap up a session in one AI and pick the work up in another; the wrap-up carries a marker the receiving session proves it holds, and both the wrap and the pickup leave receipts. Free trial: 72 hours from the first successful work tool, by calling request_trial inside the MCP (https://zambo.dev/mcp) with your email and opening the confirmation link it sends you, no card and no account. Handover pickup is always free. Day Pass: $0.99 for 24 hours. Zambo Pass: $29 for 30 days. Lifetime Pass: $250 once.

What this plugin ships: a plugin manifest and one MCP server declaration. It ships no executable code, no hooks, no skills, and no scripts.

Network and credentials: the only endpoint the plugin declares is the remote MCP server at https://zambo.dev/mcp. It requests no credentials, reads no local files, and sets no environment variables.

Install: add the plugin from the Grok Build marketplace, or point any MCP client at https://zambo.dev/mcp directly. Starts with a 72-hour free trial: call request_trial inside the MCP (https://zambo.dev/mcp) with your email, open the confirmation link it sends you, no card and no account.

License: MIT.

## If a call is refused

The refusal itself carries that path: a refused call returns a Day Pass checkout link for your saved job, an x402 payment object, and the resume instruction. The job is saved server-side, not lost. After payment, call day_pass_status; it resumes your held job, and a refused wrap resumes as your held handover. Only repeat the refused call if it did not.
