# AI Desk Privacy Notice

Last updated: 2026-12-28

AI Desk is a desktop app for using AI chat websites side by side. It is local-first: your conversations, files and settings stay on your computer. This notice explains what the app keeps locally, which internet connections it makes, and what the optional beta access service and optional accounts receive.

**Short version**

- There is no advertising, no analytics and no tracking code in AI Desk.
- AI Desk does not send your conversations, prompts or files to AI Desk servers on its own. They go only to the AI providers you choose to use, exactly as if you had opened those websites in a browser. Something you choose to send to us, such as a bug report or a shared conversation, is the exception.
- An AI Desk account is optional.
- The beta access service receives a random installation key, a one-way scrambled code of your computer, the app version, your chosen providers and the number of saves and exports this month (details below).

## Who is responsible

Yaser Alosh, yaseralosh@outlook.com. Send questions or deletion requests to that address.

## What stays on your computer

| What | Where it is used |
| --- | --- |
| Sign-in sessions for each AI provider (cookies and site data), kept in separate local profiles per session | So you stay signed in. AI Desk cannot read your provider passwords; you type them into the provider's own page |
| Your Library (saved chats, imported files, search index), Projects, workflows, notes, artifacts, citations and settings | Stored in the app's data folder on your computer |
| A local history log of chats you captured | Same folder |
| Optional API keys you enter | Encrypted with your operating system's credential storage when it is available |
| Optional calendar sign-in tokens (Google or Microsoft) | Same protection; used only to talk to your calendar provider |

Uninstalling the app does not delete the data folder by default. Delete it yourself if you want everything removed.

## AI providers

Each provider (ChatGPT, Claude, Gemini and others) opens in its own tab and talks to the provider directly. The provider's terms and privacy policy apply to what you do there. AI Desk reads the page on your computer to export, save or reuse a conversation, and when you broadcast a prompt it types that prompt into the provider tabs you selected. If you add your own API key for a provider, requests go from your computer straight to that provider.

## Internet connections the app makes

| Connection | Purpose | What it can see |
| --- | --- | --- |
| GitHub (the public `aidesk-releases` repository) | Checking for and downloading app updates | Your IP address and app version |
| The AI Desk version and driver service (hosted on Netlify) | Minimum-version check and small files that describe how provider pages are laid out | Your IP address and app version |
| Supabase (the AI Desk backend) | Optional account sign-in, the beta access service, AI Desk Exchange | See the sections below |
| Hugging Face | A small language model may be downloaded the first time you use semantic search, if it is not already included in your copy | Your IP address |
| Google or Microsoft | Only if you connect a calendar | Standard sign-in and calendar requests from your computer |

Like any internet request, each of these services sees your IP address.

## Beta access service

The beta checks whether this installation may use beta features and for how long. Every few minutes while the app is open, after you press **Activate**, it sends:

- a random public key for this installation (no name or email);
- a one-way scrambled code derived from your computer's identifier (the raw identifier never leaves your computer). It lets the beta period follow the computer, so reinstalling does not restart it;
- the app version;
- the providers you picked for the after-beta plan;
- how many saves, copies and exports you made this month (the number only), so deleting the app's data does not reset the free allowance;
- if you are signed in, your account login token, so the service can check your account and plan.

The server hashes the computer code a second time with a secret before storing it. It stores, per installation: when it first activated, when it was last seen, whether and when an account signed in, the providers you picked, and a label the operator may add. It also keeps, per computer code and per account, the earliest time it was seen. Request numbers and rate counters are kept for 10 minutes only. Your IP address is used for rate limiting as a salted hash that changes every minute.

None of this contains your conversations, prompts, files, provider accounts or cookies. Deleting your account (Settings) also removes the account's record from the beta clock. To have an installation's record deleted, contact the address above.

## Bug reports

Nothing is sent until you press **Send report**. A report holds your description, your email if you enter one, the app version and operating system, your account if you are signed in, and, unless you remove them, a screenshot of the app window and a log of recent errors. The screenshot can show your conversations, so check it before sending. The log is shown to you first, and home folder paths, full web addresses, email addresses and keys are removed from it. Reports are stored in the AI Desk backend and read only to fix problems. To have one deleted, contact the address above.

## Optional AI Desk account

You can sign in with Microsoft, Google or GitHub. AI Desk then stores your email address, which sign-in provider you used, and your plan status. It uses them to identify your account, apply your plan and, if you choose, let you submit to the Exchange. You can delete your account from Settings; this removes your profile data from the AI Desk backend.

## AI Desk Exchange and sharing

The Exchange is a public collection of prompts. Browsing it requires an internet connection. If you submit a prompt, the text you submit is sent to the AI Desk backend, reviewed, and shown publicly if approved. Do not submit anything private.

If you create a public conversation link (a feature limited to certain accounts), the conversation you choose to share is uploaded and can be read by anyone who has the link until you revoke it.

## Security

Credentials are kept in your operating system's credential storage when available. Release builds also protect the installed program files against tampering. No system is perfectly secure, so please keep your computer updated.

## Children

AI Desk is not directed at children under 13.

## Changes

If this notice changes, the date at the top changes and the new version is published in this repository.

## Contact

yaseralosh@outlook.com
