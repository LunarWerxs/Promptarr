# Changelog

What changed in each version of Promptarr, newest first.

## [2.4.2] - 2027-01-01

- **Buying and licence keys work again.**
- **Safer parts.** Several parts Promptarr is built from had known security holes and are updated.
- **Links at the foot of the page** to Promptarr on GitHub, the privacy page, the terms and our Discord.

## [2.4.1] - 2026-12-26

- **Quieter Windows notifications.** Promptarr no longer re-notifies every time a repeating SABnzbd warning's count goes up, and skips finished-download and swap info pop-ups by default so it does not double-notify beside your downloader.
- **No more stacked cards.** Notifications now appear under **Promptarr**, replace their own card per category instead of piling up in Action Center, and clear themselves once fixed. Stuck downloads wait 30 seconds before notifying, and warnings share a 15-minute cooldown per category.
- **Pick your noise level.** Right-click the tray icon and open **Notifications** to choose Problems only, Errors only, Everything, or Off.

## [2.4.0] - 2026-12-25

- **Swapping is free.** Promptarr swaps bad downloads by itself at home without a plan, for as long as you like.
- **Plus is now the ChatGPT sign-in.** Using your ChatGPT account instead of an API key is $2 a month or $20 a year, after 14 free days with no card. Your own API key and a local AI stay free.
- **Already signed in with ChatGPT?** It keeps working. Your 14 free days start with this version, unless they had already started.
- **Already have Plus or Business?** It covers the ChatGPT sign-in.

## [2.3.0] - 2026-12-25

- **Safer swaps.** A swap that was cut short is finished on the next pass, and an AI that does not answer is asked again. Turning Swap off, or taking its permission away, stops a change that is still being decided.
- **Better matching.** Double episodes, anime named by a running number, and quality profiles of shows you follow are now read correctly.
- **Nothing lost by accident.** Leaving a page with unsaved changes asks first, and your chat is still there when you come back to Home.
- **A privacy switch.** Settings, then Access, can turn off the short message Promptarr sends each time it starts.
- **A more honest installer.** It says so when another program has the port or Promptarr does not answer, and an upgrade keeps service settings you added by hand.
- **Fewer rights.** FlareSolverr no longer runs with full system rights. If Promptarr installed it for you, this upgrade moves it over.
- **Harder to lock out.** Other websites can no longer use up your sign-in tries.

## [2.2.0] - 2026-12-25

- **Promptarr Plus.** Letting Promptarr swap bad downloads by itself is now Plus: $2 a month or $20 a year for one computer. The first 14 days are free, with no card. They start the first time you set it to Swap.
- **When the free days end, it goes back to watching.** It still checks every grab and says what it would do. Your settings stay as they are.
- **A business licence** for work and government is $5 a month or $50 a year, and includes Plus.
- **Settings has a Plan page.** Buy there, or paste a key.

## [2.1.0] - 2026-12-25

The first version anyone can download.

- **Ask in plain words.** One chat sees Sonarr, Radarr, Prowlarr, your downloader, Plex and more. It finds what is wrong and lines up the fix. A change waits until you press Apply.
- **Rules in plain English.** Every grab is checked against rules you write, such as "English audio, no 4K". It starts by only watching, and swaps bad grabs once you let it.
- **Dry runs.** Judge your past downloads against your rules and change nothing.
- **Bring your own AI.** Sign in with your ChatGPT plan, use a key for Gemini, OpenAI or Anthropic, or run a local Ollama.
- **One Windows installer.** It runs as a Windows service, with an optional icon beside the clock.
