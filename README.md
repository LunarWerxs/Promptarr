<div align="center">

<a href="https://promptarr.lunarwerx.com">
  <img src="assets/og-image.png" alt="Promptarr: an AI that checks every Sonarr and Radarr grab" width="820">
</a>

<h1>Promptarr</h1>

<p>
An AI assistant for Sonarr, Radarr and the rest of your media stack.<br>
Ask in plain words. It checks, fixes and explains.
</p>

<p>
  <a href="https://github.com/LunarWerxs/Promptarr/releases/latest/download/PromptarrSetup.exe"><b>⬇️ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://promptarr.lunarwerx.com"><b>Website</b></a>
  &nbsp;·&nbsp;
  <a href="https://lunarwerx.com/discord/promptarr"><b>Discord</b></a>
</p>

<p>
  <a href="https://github.com/LunarWerxs/Promptarr/releases/latest"><img src="https://img.shields.io/github/v/release/LunarWerxs/Promptarr?label=release&color=2e7df6" alt="Latest release"></a>
  <a href="https://github.com/LunarWerxs/Promptarr/releases"><img src="https://img.shields.io/github/downloads/LunarWerxs/Promptarr/total?color=2e7df6&label=downloads" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Platform: Windows">
</p>

<br>

<img src="assets/screenshots/home.jpg" alt="Home: a box to ask anything, what needs you, and what is coming in" width="860">

### Just ask

Why is this download stuck? What came in today? Is everything healthy?<br>
One chat that sees every service. A change waits until you press Apply.

<br>

<img src="assets/screenshots/decisions.jpg" alt="Decisions: a German episode swapped for the English one, a 2160p film swapped for 1080p, and one that needs your call" width="860">

### Rules in plain English

Every grab is checked against rules you write yourself.<br>
A wrong-language dub or an oversized file is swapped while it still downloads.

<br>

<img src="assets/screenshots/dryrun.jpg" alt="Dry runs: past grabs judged again, each with Agree and Disagree" width="860">

### See it before you trust it

A dry run judges your past downloads and changes nothing.<br>
Set it to Swap when you agree with it.

<br>

<img src="assets/screenshots/services.jpg" alt="Services: Sonarr, Radarr, Prowlarr, Bazarr, Seerr, SABnzbd, qBittorrent and Jellyfin, each with what Promptarr may do" width="860">

### Works with what you run

Sonarr · Radarr · Prowlarr · Bazarr · SABnzbd · NZBGet · qBittorrent · Transmission · Plex · Jellyfin · Seerr · Profilarr · Cleanuparr

</div>

## Install

You need Windows 10 or 11 (64-bit), and Sonarr or Radarr already running.

Download [PromptarrSetup.exe](https://github.com/LunarWerxs/Promptarr/releases/latest/download/PromptarrSetup.exe) and run it. It installs Promptarr as a Windows service and adds an **Open Promptarr** shortcut to the Start menu. Your settings live in `C:\ProgramData\Promptarr`, and an upgrade keeps them.

The installer is signed by LUNARWERX LLC. Each release also lists its SHA-256 in `SHA256SUMS.txt`.

## First run

1. **Claim it.** Promptarr opens at `http://localhost:6060`. Choose a username and a password. From another computer it also asks for the **setup code**, which is in `C:\ProgramData\Promptarr\setup-code.txt`.
2. **Find your apps.** Open **Services** and press **Find my apps**. Tick what it found.
3. **Pick an AI.** Open **Settings**, then **AI model**. Use a key for Gemini, OpenAI or Anthropic, or a local Ollama. Or skip the key and sign in with your ChatGPT plan, which is part of Plus.
4. **Ask.** Type a question on **Home**.
5. **Write your rules** on **Rules**, such as "Every episode must have English audio." Promptarr shows the checklist it made from them.

## Safe by default

- **It only looks** until you allow changes, one app at a time.
- **Watch mode first.** It logs what it would do and changes nothing. Read **Decisions**, then set it to Swap on **Rules**.
- **Limits** on searches an hour, AI questions a day, and swaps of the same title a day.
- **The AI never sees a link or an indexer key.** Release names are treated as data.

## Questions

**What does it cost?** At home it is free with your own API key or a local AI, swapping included. Signing in with your ChatGPT account instead is Plus, and the first 14 days are free, with no card.

| | At home | Plus | Business |
| --- | --- | --- | --- |
| Ask, check health, clear stuck downloads | ✓ | ✓ | ✓ |
| Rules, dry runs, and watching every grab | ✓ | ✓ | ✓ |
| Swaps bad downloads by itself | ✓ | ✓ | ✓ |
| Your own API key, or a local AI | ✓ | ✓ | ✓ |
| Sign in with ChatGPT, no key needed | 14 days | ✓ | ✓ |
| Use for work and government | | | ✓ |
| Price for one computer | $0 | $2 a month or $20 a year | $5 a month or $50 a year |

Buy it inside the app: **Settings**, then **Plan**. Hosting it for other people is not included: [ask us](https://lunarwerx.com/discord/promptarr). Qualified non-profits are treated as home use; the [licence](LICENSE) says who that is. Your AI provider may charge you for its part.

**Does it replace Sonarr and Radarr?** No. It runs beside them and uses their normal API.

**How is it different from Recyclarr or TRaSH Guides?** Those set profiles ahead of time. Promptarr checks each grab after it happens, against your own rules. They work well together.

**Can other AI apps use it?** Yes. It is an MCP server at `http://localhost:6060/mcp`. Make a token in **Settings**, then **Access**.

**Should I put it on the internet?** No. If it must leave your network, put it behind a reverse proxy with HTTPS.

**The ChatGPT sign-in ends on a `127.0.0.1` page that will not load.** That is expected when Promptarr runs on another computer. Copy the whole address from the browser and paste it into the box on the sign-in page.

**Does it send anything home?** One small message each time it starts: the app's name, its version, and which kind of computer it runs on. No titles, keys, addresses or questions. If you buy a plan, it also checks your licence once a day. [How to turn it off](SECURITY.md#what-leaves-your-network).
