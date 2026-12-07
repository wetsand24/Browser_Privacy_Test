# DuckDuckGo: the part I couldn't read in the video

In the video I could only read DuckDuckGo's update checks. Its main program, the one that runs the browser, uses Windows' own encryption, which doesn't save its keys, so for most of its connections all I could see was the server name. Several viewers asked how private DuckDuckGo really is, so I ran it again on my test PC, this time with a way to read those messages as well. This is a follow-up to my 8-browser test, which is on the [main page](README.md).

## What I found

Everything DuckDuckGo's own programs sent over the internet went to DuckDuckGo's own servers. The one exception was a certificate check to DigiCert on the first start, and that was caused by my proxy's certificate, not by DuckDuckGo. The only other company involved was Google, because Windows' download service fetched parts for the browser's engine from Google's download server, which is the same thing the video showed.

Most of what it sends is usage and health messages, 21 of 43 requests on the second start and 66 of 93 on the first. DuckDuckGo calls these anonymous, and they have things like the version, which settings are on, how fast it started, how much memory it used and which onboarding step it got to. The rest is downloads (its tracker blocklist and its scam and phishing lists) and update checks.

It does send hardware details: how much memory the PC has, which processor features it has, roughly how many processor cores, whether the PC is plugged in, the Windows version, and on the first start how many monitors. The memory and processor details are in its engine's update check, which is the same check Chrome sends to Google (see the main page).

I didn't find any ID that stays with the install or with you, and no cookies were sent. Its engine's update checks have the same random values Chrome's do: a request ID that was new every time, a session ID that was new for each round of checks, and on the second start a random "ping freshness" number that the update protocol saves after one check and replaces at a later one. The one value that looked like a key was a header on its scam-list downloads, and it was exactly the same after a second fresh install, so it isn't created per install. However, both installs were on the same test PC, so I can't rule out that it comes from the PC itself, and I didn't try a second PC.

There was no location lookup. It sends the Windows region setting, which on my test PC is the default, United States, not where I am (on most PCs it's set to your own country). The servers see your IP address, as with any connection.

I never opened a website, so this is what it does on its own, not while you're browsing.

## On the board

I used the same five boxes and rules as the [main board](README.md#the-board). The row in the video came from a run where two boxes were "Not Observed" because I couldn't read everything, and this time I could read all of it, so those two have an answer now:

| Run | Unique Install ID | Hardware Details | Location Lookup | Requests To Third Parties | Processes Running After Exit | Yes Total |
|---|---|---|---|---|---|---|
| In the video | Not Observed | Yes | Not Observed | Yes, via Windows | Yes | 3 |
| This follow-up | No | Yes | No | Yes, via Windows | Yes | 3 |

The total stays at 3, and both "Not Observed" boxes are now "No", because I could read everything and by the rules neither box gets filled.

Location Lookup is "No", but one message does have a `region` field. That's copied from the Windows region setting (Settings, Time & language), not looked up, and I don't count a value copied from a Windows setting as a location lookup. Opera GX's `country`, which is a Yes on the main board, is different, because it was my real country and not the test PC's setting, so Opera got it from somewhere other than Windows. On my test PC the setting was left at the default, United States, but on most PCs it's set to the country you live in.

Processes Running After Exit is the same as in the video. A minute after I closed the window (after the first start this time), DuckDuckGo and 9 of its engine programs were still running, but they didn't make any connections in that minute.

## How I tested it

The test PC is set up the same as the one in the video, a virtual machine and not my own PC. I rebuilt it on 5 December with the same settings, which are Windows 11 build 26300, 4 cores, 6 GB of memory, the Windows region left at United States and the clock on UTC, and I reset it to its clean snapshot before every run.

The big difference this time is that I put a proxy in the middle so I could read the main program's messages. I set the test PC to trust a certificate from my lab router, and the router opened every encrypted connection, read it and passed it on. I didn't do this in the video's runs, where the browsers saved their own keys and nothing was changed on the way. A normal PC doesn't trust my certificate, so this setup only works in the lab.

DuckDuckGo accepted the proxy on every connection, so nothing was hidden. To make sure the proxy didn't change how browsers behave, I ran Chrome through it too, and it sent the same kinds of messages and about the same number (51 readable requests through the proxy, 47 on the same rebuilt test PC without it, and 41 in the video's run).

I installed DuckDuckGo from its app package, opened it and didn't touch anything for 5 minutes. Then I closed it, waited a minute and ended the 10 programs it left running, the same as in the video's run (this makes it report an unclean exit on the next start). After that I opened it again for another 5 minutes, again without touching anything.

To tell an install ID apart from a fixed value, I did a second fresh install and compared every value, without ever printing the values out. Both installs were on the same test PC, reset in between, so anything that comes from the PC itself looks the same in both.

Other differences from the video's run, for a fair comparison:
- This was version 0.182.0.0, and the video used 0.183.2.0. It checked for an update and was offered 0.183.3.0, but it didn't install it on either start.
- The first start loaded this time. In the video it stayed on a blank "Loading..." page every time on that test PC, and this time it showed its Welcome page. I don't know why. A few things were different: the proxy was on, the test PC had been rebuilt, Windows had updated itself to a newer build (26300.9974) after the reset, and the browser was the older 0.182.0.0. In the video's lab this same 0.182.0.0 updated itself on its first start and still showed the blank page, and this time it didn't update.
- I recorded it on 6 December 2026 (UTC).

## What it sent on the second start (5 minutes, nothing touched)

There were 43 readable requests from DuckDuckGo's own programs, or 40 without its updater, which is how the main board counts (the video's run had 15 readable). That's every request they made over the internet. Its engine also searched the local network for Chromecast-type devices, but that's a local search and nothing was sent out.

| Server | Requests | What it is | What's in it |
|---|---|---|---|
| improving.duckduckgo.com | 21 | Usage and health messages ("pixels") | App version, settings and their on/off state, startup timings, memory use, open window and tab counts, the onboarding step, CPU core group, plugged in or on battery, Windows version, language and the Windows region setting |
| staticcdn.duckduckgo.com | 9 | Downloads: tracker blocklist, privacy settings file, HTTPS-upgrade lists, in-browser messages, its own update check | Nothing sent, only downloads |
| gclient-browser.duckduckgo.com | 7 | Update checks for its engine's parts (the same kind Chrome sends to Google, but to DuckDuckGo's server) | Memory, processor features, Windows version, whether the PC is managed by a company (`domainjoined`), and the random request, session and ping-freshness values I mentioned above |
| duckduckgo.com | 6 | Updates to its phishing, malware and scam lists, about every 30 to 60 seconds | Only which list and which version, plus a key header that was the same on both installs. No website, since nothing was visited |

Separately from DuckDuckGo, Windows' download service made 9 downloads from Google's download server (`edgedl.me.gvt1.com`) for the engine's parts, the same as in the video.

The first start, which loaded this time, sent more of the same: 93 requests (92 to DuckDuckGo plus the certificate check my proxy caused), mostly usage messages (66). One of them reports that the install was put in the control group of a test called `contentScopeExperiment11`, along with the date it joined.

## What DuckDuckGo says about the usage messages

DuckDuckGo calls the messages to improving.duckduckgo.com pixels. It says requests to "the one-pixel image at improving.duckduckgo.com" are anonymous and that "the information is only used by us to improve our products". The same page says "None of the above types of requests have personally identifiable information embedded in them, and we do not store any IP addresses associated with them." I can't check what happens on their servers, but I can check what left the PC, and I didn't find an ID that stays with the install or any cookies in it.

## Some of the messages

| Message | What it says |
|---|---|
| `ml_windows_app-launch_as-nondefault` | The browser was opened and it isn't the default browser, with the language and the Windows region setting |
| `win_memory-usage` | How much memory the browser is using, and how many windows and tabs are open |
| `win_wide.startup_timing` (and a matching JSON message) | About 25 timings of how long each part of startup took, plus the CPU core group and whether it's plugged in |
| `m_windows_ai_features_state_daily` (first start) | Which of its AI features (Duck.ai, Search Assist) are on |
| `win_monitor-count_d` (first start) | How many monitors the PC has |
| `/service/update2/json` | Asks whether any of the engine parts need an update, with the memory and processor details |

## What I didn't test

- Browsing, since I never opened a website.
- Settings. I didn't look for a switch that turns the usage messages off.
- Clicking through its setup screens.
- More than 5 minutes per start, or more than one run.
- A second, different PC.
- An install from DuckDuckGo's website (I used the app package). DuckDuckGo says the browser installed that way creates a registry marker with no ID in it, which stays after you uninstall.
- What happens on DuckDuckGo's servers.

## Sources (read 6 December 2026)

- DuckDuckGo help, anonymous usage ("atb"): https://duckduckgo.com/duckduckgo-help-pages/privacy/atb
- DuckDuckGo privacy policy: https://duckduckgo.com/privacy
- DuckDuckGo help, phishing and malware protection: https://duckduckgo.com/duckduckgo-help-pages/privacy/phishing-and-malware-protection
- DuckDuckGo help, Scam Blocker: https://duckduckgo.com/duckduckgo-help-pages/threat-protection/scam-blocker
- DuckDuckGo's tracker blocklists: https://github.com/duckduckgo/tracker-blocklists
- DuckDuckGo's privacy configuration: https://github.com/duckduckgo/privacy-configuration
- Chromium's update protocol (the update checks, including ping freshness): https://chromium.googlesource.com/chromium/src/+/main/docs/updater/protocol_4.md
