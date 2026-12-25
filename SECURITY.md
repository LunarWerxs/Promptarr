# Security policy

## Supported versions

Promptarr is under active development. Security fixes are made against the **latest release only**.
Please update to the newest release before you report a problem.

| Version | Supported |
| ------- | --------- |
| Latest release | Yes |
| Older releases | No |

## Reporting a vulnerability

Please **do not** open a public issue that contains exploit details, proof-of-concept code, or anything else that
could put existing users at risk before a fix ships.

Instead, use GitHub's private [Report a vulnerability](https://github.com/LunarWerxs/Promptarr/security/advisories/new)
form, on the repository's **Security** tab. Or open a normal issue that asks us to contact you, without the details,
or ask for a private channel on [Discord](https://lunarwerx.com/discord/promptarr).

Please include:

- The Promptarr version, and whether you used the Windows installer or built from source.
- Which AI provider you use, if it matters to the problem.
- Steps to reproduce, or a small example.

You should receive an acknowledgment as soon as reasonably possible. Once a fix is out, we can credit you if you want.

## Where your secrets live

- Promptarr keeps your service keys and AI keys in its settings folder (`C:\ProgramData\Promptarr` on Windows). Keep that folder private, and back it up with care.
- The first person to load the setup page owns the instance. Claim it before the port is reachable from anywhere you do not trust.
- Promptarr is not meant to face the internet. If it has to leave your network, put it behind a reverse proxy with HTTPS.
- Never paste an API key, a token or a sign-in address into a public issue.

## What leaves your network

- If you buy a plan or open its payment page, Promptarr asks Connections, which sells the licences, once a day whether it is still good. It sends a one-way code that stands for this computer, and your key once, when you type it in. Without a plan it asks nothing.
- Each time it starts, Promptarr sends one message to LunarWerx: the app's name, its version, the operating system and the processor type. It holds no titles, keys, addresses, file paths or questions. To turn it off, open **Settings**, then **Access**, and use the switch under **Privacy**. Or set the environment variable `PROMPTARR_NO_PING` (or `DO_NOT_TRACK`) to `1` for the whole computer, then restart the Promptarr service.
- Your AI provider receives the narrow questions Promptarr asks it. It never receives a link or an indexer key.
- Anything an indexer returns is treated as data, not as instructions.
- If you sign in with your ChatGPT plan, the sign-in goes to ChatGPT. Read the provider's own terms for how it handles your data.
