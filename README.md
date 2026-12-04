# What 8 browsers send before you click anything

The full list from my video: every message I showed, every switch I changed, every maker statement I quoted, and how I tested.

▶️ Video: https://youtu.be/ljCm-EBAIxY

## What this is

I installed 8 browsers, one at a time, on a freshly reset Windows 11 test PC, opened each one and touched nothing for 5 minutes. On that PC the browsers save their own encryption keys, so I could open their messages and see what is inside, not just the server names. For Chrome, Edge and Firefox I then clicked through the welcome screens, reopened them, and turned off their privacy switches (one each for Chrome and Edge, two for Firefox; for Edge: the personalization switch "Allow Microsoft to save your browsing activity"). For Edge I also tested its startup boost switch.

DuckDuckGo's first start never got past a blank loading page on my test PC, so its row on the board comes from its second start, also untouched.

Values that would locate me (my IP address, my province) stay covered. IDs, dates and hardware values from the lab PC are shown as they were on screen; the lab PC is deleted after the test.

## The rule (the same for every browser)

- **The 5 minutes:** they start when the browser is launched. Nothing is clicked. Each box on the board comes from these 5 minutes.
- **The fifth box:** whether the browser's own programs are still running a minute after its window is closed.
- **"Not Observed":** there was traffic I could not read (an updater or report that doesn't save its keys, or an encrypted report), and nothing readable showed it. **"No"** means everything I could have seen was readable and it wasn't there.
- **One run per browser**, unless this page names the extra run. The extra runs are listed under "How I tested".

## The board

| Browser | Unique Install ID | Hardware Details | Location Lookup | Requests To Third Parties | Processes Running After Exit | Yes Total |
|---|---|---|---|---|---|---|
| Chrome | Yes | Yes | Yes (1) | No | No | 3 |
| Edge | Yes | Yes | Yes (2) | Yes | Yes: 7 programs restarted (3) | 5 |
| Firefox | Not Observed (4) | Yes | Yes | Yes | No | 3 |
| Brave | Not Observed | Not Observed | Not Observed | No | No (5) | 0 |
| Opera GX | ID Field Sent (6) | Yes | Yes (7) | Yes | No | 4 |
| DuckDuckGo | Not Observed | Yes | Not Observed | Yes, via Windows (8) | Yes | 3 |
| Zen | Yes | No | Yes | Yes | No (9) | 3 |
| LibreWolf | No | No | No | Yes | No | 1 |

How a box is filled:
- **Unique Install ID** (in the video: "anything that identifies this install"): "Yes" when I saw an ID field and the maker describes it as an ID. "ID Field Sent" when I saw a field that could work like one but the maker doesn't say what it is. It counts as a filled box.
- **Hardware Details**: memory or processor details in a message.
- **Location Lookup**: a country lookup, or a location field in a message or in a reply.
- **Requests To Third Parties**: a connection to a company that isn't the browser's maker, made by the browser's own programs, or by Windows on the browser's behalf (marked "via Windows").
- **Processes Running After Exit**: the browser's own programs still running 60 seconds after I closed its window.
- **Yes Total**: how many of the five boxes are filled.

In the video the board shows a plain "Yes" where this table adds a detail after it ("Yes: 7 programs restarted", "Yes, via Windows"). The detail is in the notes below.

Notes:
1. Chrome: Google's reply to the feature-test list download carries `x-country: ca`; Chromium's seed format describes this value (on the older field the header replaced) as the "country code of the client, according to IP address".
2. Edge: the news page's report carries my country and my province. The country is marked `reason=RevIP:ca`, an IP address lookup on Microsoft's side. There is no city in it.
3. Edge: two untouched closes didn't work (the first found no window to close, the second left a window open), so this cell comes from closes in later runs, after clicking (see "What stays behind").
4. Firefox: the browser sent no report while untouched. After Continue on its welcome box, its reports carry a client ID (round two).
5. Brave: the browser itself was gone. Its updater was installing a download from Brave's update server, with no connections.
6. Opera GX: a field named `uuid` in 4 requests: the two speed dial requests share one value, and the feature and teaser servers each got a different one. Opera doesn't say what they are.
7. Opera GX: a `country` field in its first requests. Where Opera got it isn't shown.
8. DuckDuckGo: every row cell is from its second start. Its own programs only contacted DuckDuckGo; Windows' download service fetched the updates its engine asked for from a Google download server.
9. Zen: measured in a short extra run (see "How I tested").

Readable requests sent by each browser's own programs in the 5 minutes (updaters and Windows not counted):

| Chrome | Edge | Firefox | Brave | Opera GX | DuckDuckGo | Zen | LibreWolf |
|---|---|---|---|---|---|---|---|
| 41 | 189 | 124 | 117 | 276 | 15 (second start) | 179 | 74 |

A high count isn't the same as more private or less private. What's inside the messages matters more, which is why the board uses the five boxes.

## Every message shown in the video

Each proof screen in the video is here as the exact text that was on screen, in [`screens/`](screens/). "Message 32" means the 32nd readable request in that run. Times are seconds after the browser was launched for the test, except where a screen says otherwise. A few entries in the lists on this page didn't make the final cut of the video; they are kept here because they are part of the same test.

| Screen | Browser | Sent to | What was in it (as shown) | Lab run, message |
|---|---|---|---|---|
| [chrome-update](screens/chrome-update.txt) | Chrome | update.googleapis.com `/service/update2/json` | Update check: `domainjoined: false`, `hw` with `physmemory: 6` and the `avx`/`sse*` flags, Windows version 10.0.26300.9457, `prodversion: 158.0.8127.108`, a `requestid` and `sessionid` | r1_chrome, message 3, 32.4 s |
| [chrome-country](screens/chrome-country.txt) | Chrome | reply from clientservices.googleapis.com `/chrome-variations/seed` | Reply header `x-country: ca` | r1_chrome, reply to message 2, 30.9 s |
| [chrome-folae](screens/chrome-folae.txt) | Chrome | www.google.com `/async/folae` | `client_locale = en-US`, `client_country = us` (the test PC's Windows region setting, United States, on a first start) | r1_chrome, message 11, 43.5 s |
| [chrome-usage](screens/chrome-usage.txt) | Chrome | clientservices.googleapis.com `/uma/v2` | Usage report: `client_id` 10135896426117711204, memory 6142 MB, screen 1280 x 720, GPU vendor 5140, GenuineIntel, 4 cores, motherboard "Microsoft Corporation / Virtual Machine", BIOS "VRTUAL - 1", antivirus state on, 2,529 histogram events, `time_zone_offset_from_gmt_sec: 0` (the test PC's clock ran on UTC) | r1_chrome, message 32, 90.8 s |
| [chrome-list](screens/chrome-list.txt) | Chrome | Google servers | Every request I could read in the 5 minutes (41) | r1_chrome |
| [edge-config](screens/edge-config.txt) | Edge | config.edge.skype.com `/config/v1/Edge/158.0.4370.45` | `clientid` -1141246627426137562, `installdate` 1796255357 (2 December 2026), Windows version, `devicefamily = desktop` | r1_edge, message 4, 15.3 s |
| [edge-update](screens/edge-update.txt) | Edge | edge.microsoft.com `/componentupdater/api/v1/update` | `hw` with `physmemory: 6` and the CPU flags, `domainjoined: false`, Windows version | r1_edge, message 16, 16.7 s |
| [edge-list](screens/edge-list.txt) | Edge | ntp.msn.com, assets.msn.com and others | The news page's requests, 41 to 57 s | r1_edge |
| [edge-news](screens/edge-news.txt) | Edge | browser.events.data.msn.com `/OneCollector/1.0` | The news page's report: `installId`, `localId`, `clientId`, `muid`, `isSignedIn: false`, `mktgeoCountryCode: ca`, the cookie value with `reason=RevIP:ca`, `geoSubdivision` (covered: my province), `geoCityCf: 8` and `geoCountryCf: 8` (one-digit confidence scores, not places), `detectedIP` (covered), `tz: +00:00` (the test PC's UTC clock) | r1_edge, message 51, 42.5 s |
| [edge-after](screens/edge-after.txt) | Edge | (programs and connections after close) | With startup boost on as shipped: 7 msedge.exe started 1.6 to 2.9 s after the close, the main one with `--no-startup-window`; 18 connections, all from msedge.exe; the updater running since before Edge was opened. With startup boost off: no msedge.exe, 1 connection 0.2 s after the close | r3_edge_controls, closes c1 and c2 |
| [firefox-installer](screens/firefox-installer.txt) | Firefox | incoming.telemetry.mozilla.org | Firefox's installer (setup.exe) connected to Mozilla's report address 80.9 s before the test began; 1 encrypted connection, not readable | r1_firefox, before the test |
| [firefox-country](screens/firefox-country.txt) | Firefox | location.services.mozilla.com `/v1/country` | Country lookup with `key=` (the same key in every Firefox and Zen install: built into the browser, not an ID for this PC) | r1_firefox, message 1, 9.1 s |
| [firefox-update](screens/firefox-update.txt) | Firefox | aus5.mozilla.org `/update/6/Firefox/...` | Windows version, `ISET:SSE4_2` and `MEM:6143` in the address | r1_firefox, message 6, 16.0 s |
| [brave-update](screens/brave-update.txt) | Brave | go-updater.brave.com `/extensions` | Update check: `hw` present and empty; Windows version | r1_brave, message 2, 57.4 s |
| [brave-ping](screens/brave-ping.txt) | Brave | usage-ping.brave.com `/1/usage/brave-core` | All 14 parameters: `daily`, `weekly`, `monthly`, `first` = true, `woi = 2026-11-30`, `dtoi = 2026-12-03`, `ref = BRV001`, `braveSearch`, `googleSearch`, `otherSearch`, `staleSearch` = 0, version, platform, channel | r1_brave, message 10, 58.7 s |
| [brave-after](screens/brave-after.txt) | Brave | (programs after close) | 3 BraveUpdate.exe, the delta installer and 2 setup.exe, all started during the 5 minutes; brave.exe none; 0 connections | r1_brave, after close |
| [opera](screens/opera.txt) | Opera GX | merchandise.opera-api.com, gaming-ext-merchandise.opera-api.com, sd-images.operacdn.com | `partner-rules`, `search-ads/keywords`, `game-deals/suggestions` with `country=ca`, `language=en-us`, `ab_bucket=200`; keyword lists named for shopping, travel and games (Roblox, Fortnite, Valorant, Minecraft, Xbox Game Pass) | r1_operagx, 12.6 to 13.0 s |
| [opera-tiles](screens/opera-tiles.txt) | Opera GX | www.temu.com, crunchyroll.com | 9 requests: the two home pages, then site icons and a preview image, fetched in the background with no cookies sent | r1_operagx, messages 36 to 75, 19.8 to 24.5 s |
| [opera-list](screens/opera-list.txt) | Opera GX | (all) | Every request I could read in the 5 minutes (276) | r1_operagx |
| [opera-install](screens/opera-install.txt) | Opera GX | Opera servers, during the install | opera.exe: 0 connections. The installer (4) and Browser Assistant (1): 5 encrypted connections to Opera, not readable. Plus 2 plain-HTTP certificate checks by the installer, with nothing about the PC in them | r1_operagx, before the test |
| [ddg-update](screens/ddg-update.txt) | DuckDuckGo | gclient-browser.duckduckgo.com `/service/update2/json` | Update check: `hw` with `physmemory: 6` and the CPU flags, Windows version, `domainjoined: false` | r1_duckduckgo_d, second start, message 2, 63.3 s |
| [ddg-list](screens/ddg-list.txt) | DuckDuckGo | (all) | Second start: 28 connections by its own programs, all to duckduckgo.com names; then 26 by Windows' download service (BITS) to edgedl.me.gvt1.com | r1_duckduckgo_d, second start |
| [ddg-after](screens/ddg-after.txt) | DuckDuckGo | (programs after close) | DuckDuckGo.exe and 9 DuckDuckGo.WebView.exe, all started with the second start, none after the close; 0 connections | r1_duckduckgo_d, after close |
| [zen-usage](screens/zen-usage.txt) | Zen | incoming.telemetry.mozilla.org `/submit/firefox-desktop/usage-reporting` | Daily usage report: `usage.profile_id`, `usage.profile_group_id`, Windows build 26300, `is_default_browser: false`, app version 161.0, `first_run_date` | r1_zen_c, message 69, 48.8 s |
| [added-chrome](screens/added-chrome.txt), [added-chrome-peruser](screens/added-chrome-peruser.txt), [added-edge](screens/added-edge.txt), [added-firefox](screens/added-firefox.txt), [added-brave](screens/added-brave.txt), [added-operagx](screens/added-operagx.txt), [added-zen](screens/added-zen.txt), [added-duckduckgo](screens/added-duckduckgo.txt) | all | (Windows) | What each installer added to Windows (see "What stays behind") | footprint of each run |

Messages shown on cards only (no proof screen):

| Browser | Sent to | What it is | Lab run |
|---|---|---|---|
| Firefox | private.canadianshield.cira.ca `/dns-query` | Website lookups over an encrypted connection (DNS over HTTPS), from about 45 s | r1_firefox |
| Firefox | www.google-analytics.com `/g/collect` | One hit from the "Donate to Mozilla Foundation" page Firefox opened by itself on the second start | Firefox round two, reopen |
| Firefox | incoming.telemetry.mozilla.org `/deletion-request` | With both switches off: a request to delete what was already sent | Firefox round two, switches off |
| Brave | collector.bsg.brave.com | Product analytics (P3A), twice in 5 minutes (105 s and 292 s), encrypted inside | r1_brave |
| Edge | browser.events.data.msn.com | 67 reports from the news page in 5 minutes, before and after the personalization switch | Edge round two |

## Every switch I changed

| Browser | Switch (exact name) | Where | As shipped | What I set | What happened |
|---|---|---|---|---|---|
| Chrome | "Help make Google Chrome better by automatically sending usage statistics and crash reports to Google." | Box on Google's download page (google.com/chrome) | Ticked | Unticked, in a separate install on a freshly reset PC | No usage report (`/uma/v2`) in 5 minutes; everything else I could read was still there (39 readable requests against 41). That install went into the user's folder, so it added an update task and a sign-in entry and no services |
| Chrome | "Help improve Chrome's features and performance" | Settings › You and Google › Google services | On | Off, then reopened | 0 usage reports (4 before). Everything else still went out |
| Edge | "Allow Microsoft to save your browsing activity including history, usage, favorites, web content, and other browsing data to personalize and improve Microsoft Edge and Microsoft services like ads, search, shopping, news, and Copilot." | Settings › Privacy, search, and services | On | Off, then reopened | The same 67 news-page reports in 5 minutes, under a new ID (`clientIdReason: NewClientIdAssigned`; the reopen before had `ValidClientIdFromCookie`). Microsoft describes this switch as personalization with your browsing history when you're signed in; I wasn't |
| Edge | "Startup boost" | Settings › System and performance › System | On | Off, then closed Edge | With it on, 7 Edge programs restarted 1.6 to 2.9 s after the close and made 18 connections. With it off, none came back; 1 connection 0.2 s after the close |
| Edge | Microsoft's news setting on the start page | Start page | | | I don't have a clean test of it, so I give no result |
| Firefox | "Send technical and interaction data to Mozilla" | Settings › Permissions and data › Firefox data collection and use | On | Off, together with the switch below, then reopened | No reports I could read (15 before). One request still went to Mozilla's report address: `/deletion-request` |
| Firefox | "Send daily usage ping to Mozilla" | same place | On | Off (with the one above) | as above |

Not changed: Chrome's and Edge's welcome screens were clicked through without signing in ("Stay signed out", then "No thanks" in Chrome). Edge's last welcome screen had two switches already on ("Personalize your Microsoft experiences" and "Bring recent data from other browsers"); I left them on. Firefox's welcome box has a "Manage diagnostic and interaction data" option; I left it closed. Brave's and Opera's switches were not tested.

## Maker statements quoted in the video

| Topic | What the maker says | Link |
|---|---|---|
| Chrome updater | "It doesn't require the assignment of an identifier to each installation, and doesn't allow Google to match the updates of the same Chrome installation over time." | https://support.google.com/chrome/answer/14697318 |
| Chrome usage report ID | "Chrome generates a random unique identifier for reports sent from your device. ... Every time you disable or enable this feature, a new identifier will be generated." | https://support.google.com/chrome/answer/14746339 |
| Chrome models | "non-personalized models used to improve browser behavior around page load performance and features such as Translate." | https://chromium.googlesource.com/chromium/src/+/main/components/optimization_guide/core/delivery/prediction_model_download_manager.cc |
| Chrome AI Mode check | "Utility service to check if the profile is eligible for AI mode features." and `kRequestPath[] = "/async/folae"` | https://chromium.googlesource.com/chromium/src/+/main/components/omnibox/browser/aim_eligibility_service.h and `.cc` |
| Chrome feature-test country | Chromium's seed format describes this value (on the older field the `X-Country` header replaced) as the "country code of the client, according to IP address" | https://chromium.googlesource.com/chromium/src/+/main/components/variations/proto/variations_seed.proto |
| Chrome settings | "This feature cannot be disabled." (the component updater) | https://chromium.googlesource.com/chromium/src/+/main/components/update_client/net/network_impl.cc |
| Chrome updater service | "GoogleUpdater is a service that helps keep Chrome up to date. It regularly checks for new updates, and installs them when they're available." | https://support.google.com/chrome/answer/14697318 |
| Chrome update schedule | "The scheduler creates a --wake client every hour" and "The updater will not check for updates if the last check was less than five hours ago." | https://chromium.googlesource.com/chromium/src/+/main/docs/updater/design_doc.md |
| Chrome elevation service: repairs the updater | "It repairs the Chrome updater (Google Update) when the algorithm detects that Chrome is not being updated." | https://chromium.googlesource.com/chromium/src/+/main/chrome/elevation_service/README.md |
| Chrome elevation service: protects saved cookies | No single Google page says this; it rests on these two pages together. Google's security blog: "In Chrome 127 we are introducing a new protection on Windows that improves on the DPAPI by providing Application-Bound (App-Bound) Encryption primitives. ... We will be migrating each type of secret to this new system starting with cookies in Chrome 127." and App-Bound Encryption "relies on a privileged service" (the blog doesn't name that service). Chromium's own notes: "This directory contains the interface to the application-bound encryption primitives that are implemented by the elevation service". | https://security.googleblog.com/2024/07/improving-security-of-chrome-cookies-on.html , https://chromium.googlesource.com/chromium/src/+/main/chrome/browser/os_crypt/README.md |
| Edge ID | "The data is sent with a resettable identifier that's unique to your browser." | https://learn.microsoft.com/en-us/legal/microsoft-edge/privacy |
| Edge news location | "A scrubbed version of your IP address is also used to tailor the content to your general region." | https://learn.microsoft.com/en-us/legal/microsoft-edge/privacy |
| Edge personalization switch | "To turn off the collection and use of your Microsoft Edge browsing history for personalized search results and news: ... turn off the Allow Microsoft to save your browsing activity ... toggle." and "Your browsing history is collected and used for personalization only if all of the following conditions are met: You're signed in to a non-child Microsoft account." | https://learn.microsoft.com/en-us/legal/microsoft-edge/privacy (formerly https://learn.microsoft.com/en-us/microsoft-edge/privacy-whitepaper/) |
| Edge news setting | "To turn off Microsoft News content, select the customize button on the new tab page." | https://learn.microsoft.com/en-us/legal/microsoft-edge/privacy |
| Edge and ScorecardResearch | Microsoft: "Microsoft products often include web beacons or similar technologies from third-party analytics providers." Comscore: "ScorecardResearch, a service offered by Full Circle Studies, Inc. which is also part of the Comscore internet ratings and research group" | https://www.microsoft.com/en-us/privacy/privacystatement , https://www.comscore.com/About/Privacy-Policy |
| Edge startup boost | "Allows Microsoft Edge processes to start at OS sign-in and restart in background after the last browser window is closed." | https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/startupboostenabled , https://support.microsoft.com/en-us/edge/get-help-with-startup-boost |
| Edge Update | "Minimum number of minutes between automatic update checks. Set this policy to the value 0 to disable all periodic network traffic by Microsoft Edge Update." | https://learn.microsoft.com/en-us/deployedge/microsoft-edge-update-policies |
| Firefox country lookup | "In order to set the right default search engine for your location, Firefox will perform a geolocation lookup once by contacting Mozilla's servers and store the country-level result locally." | https://support.mozilla.org/en-US/kb/how-stop-firefox-making-automatic-connections |
| Firefox encrypted lookups | Turned on by default in the US, Canada, Ukraine and Russia (Mozilla's `doh-config` settings); in Canada the provider is CIRA Canadian Shield. Mozilla, July 8, 2021: "Once enrolled, Firefox users located in Canada will see a terminology panel pop up that will ask them to approve or opt out of DoH protection." | https://firefox.settings.services.mozilla.com/v1/buckets/main/collections/doh-config/records , https://blog.mozilla.org/en/mozilla/news/firefox-by-default-dns-over-https-rollout-in-canada/ |
| Firefox network checks | "Resolve the "safe-search" variants of google.com and youtube.com to determine if the network redirects to them. On Windows and macOS, detect parental controls enabled in the operating system." | https://support.mozilla.org/en-US/kb/configuring-networks-disable-dns-over-https |
| Firefox memory in the update check | Bug 1366917, "Provide ability to include the system's RAM in the update URL": "It looks like this will be needed for the Firefox 32 to Firefox 64 migration via app update." | https://bugzilla.mozilla.org/show_bug.cgi?id=1366917 |
| Firefox install ping | "The install pings contain some data about the system and the installation process, sent whenever the installer exits." and "The Full Installer and Stub Installer send a ping just before they exit" | https://firefox-source-docs.mozilla.org/toolkit/components/telemetry/data/install-ping.html |
| Firefox Maintenance Service | "allows application updates to occur in the background, without requiring you to click Yes in the Windows User Account Control (UAC) dialog." | https://support.mozilla.org/en-US/kb/what-mozilla-maintenance-service |
| Firefox Default Browser Agent | "a Windows-only scheduled task that runs in the background once a day ... This task collects information related to the system's current and previous default browser setting" | https://support.mozilla.org/en-US/kb/telemetry-collection-windows-default-browser-trend , https://firefox-source-docs.mozilla.org/toolkit/mozapps/defaultagent/default-browser-agent/index.html |
| Zen and Mozilla's profile ID | Mozilla: `usage.profile_id` is "A UUID uniquely identifying the profile, not shared with other telemetry data." | https://dictionary.telemetry.mozilla.org/apps/firefox_desktop/pings/usage-reporting |
| Zen | "We try to disable all telemetry data collection in Zen. But, we may have missed some." | https://zen-browser.app/privacy-policy/ |
| Brave Safe Browsing | "On desktop, we proxy this service in order to prevent your IP address from being shared with Google." | https://brave.com/privacy/browser/ |
| Brave usage ping | "It contains no personal data or personally identifying information." On by default in Brave's code: `RegisterBooleanPref(kStatsReportingEnabled, true` | https://github.com/brave/brave-browser/wiki/Brave%E2%80%99s-Capture-of-Usage-Data , https://github.com/brave/brave-core/blob/master/browser/brave_local_state_prefs.cc |
| Brave product analytics | "The Browser sends us anonymous reports to alert us to product problems and necessary improvements.", what they cover: "The report only describes general use of the Browser or other Brave products, such as a general range of how many extensions are installed, a general range of how many tabs are open, and whether features like Shields, Rewards, and Ads are switched on.", and "You can deactivate Privacy-Preserving Product Analytics in Settings." STAR: "All answers are safeguarded by STAR ... STAR guarantees that Brave only accesses an answer if several users reported the same one" and data "will be readable only if other users have contributed the exact same values". | https://brave.com/privacy/browser/ , https://support.brave.app/hc/en-us/articles/9140465918093-What-is-P3A-in-Brave , https://brave.com/privacy-updates/19-star/ |
| Brave updates | "The task runs once per hour. But it actually only checks for updates every 5 hours." | https://github.com/brave/brave-browser/wiki/Brave-omaha |
| Brave elevation service | "Currently, the elevation service is only used to install the Brave VPN services once the browser detects the product was purchased." | https://github.com/brave/brave-core/blob/master/elevation_service/README.md |
| Opera start page | "Some Speed Dials are ads provided by our advertising partners." and "You may also choose not to receive Speed Dial suggestions, or to adjust your Speed Dials by deleting preset options based on your own preference." | https://www.opera.com/legal/privacy |
| Opera Browser Assistant | "Opera for computers on Windows includes a component called Browser Assistant that displays notifications promoting the browser's features or the browser itself." and "You can opt out of this data collection through the Settings menu under 'Privacy and Security', by disabling 'Display promotional notifications'." | https://www.opera.com/legal/privacy |
| LibreWolf | "Completely disable telemetry, including crash report, normandy, studies and personalized recommendations." FAQ on its connections: "they fetch necessary updates to security features and blocking lists." | https://librewolf.net/docs/features/ , https://librewolf.net/docs/faq/ |
| LibreWolf updates on Windows | "For automatic updates (recommended), the installer includes the option to install LibreWolf WinUpdater. Enable the option "Schedule Automatic Updates" to automatically let WinUpdater create the update task." Both options are unticked by default in the installer script (`Section /o`). | https://librewolf.net/installation/windows/ |
| Brave's ad blocker | "Third-party ad & tracker blocking, on every page you visit." and "By default, Brave Shields are on for every site you visit." | https://brave.com/shields/ |
| Opera GX for gamers | Opera's own headline: "The Gaming Browser" | https://www.opera.com/gx |
| DuckDuckGo's start | "DuckDuckGo began as an idea for a better search engine experience." and "We launched the DuckDuckGo Private Browser on Windows." | https://duckduckgo.com/about |
| DuckDuckGo | "For web page rendering, the browser uses the underlying operating system rendering API. (In this case, it's a Windows WebView2 call that utilizes the Blink rendering engine underneath.)" | https://spreadprivacy.com/windows-browser-open-beta/ |

Browser use figures ("the most used browser", "the big names on Windows"): StatCounter, November 2026. All platforms worldwide: Chrome 69.63 %, Safari 16.24 %, Edge 5 %, Firefox 2.48 %. Desktop worldwide: Chrome 67.65 %, Edge 12.61 %, Safari 7.63 % (no Windows version), Firefox 5.64 %, Opera 1.88 %. Sources: https://gs.statcounter.com/browser-market-share and https://gs.statcounter.com/browser-market-share/desktop/worldwide . StatCounter has no Windows-only table, so "the big names on Windows" means the three largest desktop browsers that run on Windows.

## Chrome

- **Version:** 158.0.8127.108
- **Installer:** Google's online installer (ChromeSetup.exe) from https://www.google.com/chrome/ , downloaded on the test PC with Edge. The box on that page that says Chrome will automatically send usage statistics and crash reports to Google was ticked when the page loaded, and I left it ticked. Installed with `/silent /install`. A separate run with the box unticked is under "Every switch I changed".
- **First screen:** "Sign in to Chrome". Left alone.
- **Everything went to Google**, including 3 updater connections I couldn't read. No other company in 5 minutes.

Messages in the first run, nothing touched:

| When | Server | What it is | Field names |
|---|---|---|---|
| 31 s | clients2.google.com `/time/1/current` | Gets the correct time | `cup2key`, `cup2hreq` |
| 31 s | clientservices.googleapis.com `/chrome-variations/seed` | List of the feature tests Google is running. Google's reply carries `x-country: ca`, the country worked out from the IP address. | `osname`, `channel`, `milestone` |
| 32 s | update.googleapis.com `/service/update2/json` | Update check: asks whether any of Chrome's parts need an update | `os.version`, `hw.physmemory`, `hw.avx`, `hw.sse` (and the other `hw.sse*` flags), `domainjoined`, `prodversion`, `requestid`, `sessionid`; later checks add `installdate`, `cohort` |
| 39 to 75 s | optimizationguide-pa.googleapis.com | Downloads models that Google says help with page loading and features like Translate | `GetModels` request; downloads with `name`, `target` |
| 40 to 87 s | clients2.google.com `/service/update2/crx`, clients2.googleusercontent.com, www.googleapis.com `/chromewebstore/v1.1/items/verify` | Fetches and checks Google Docs Offline from Chrome's web store (I installed no extension) | `os`, `arch`, `prod`, `prodchannel`, `prodversion`, `lang`, `acceptformat`, `x`; verify: `protocol_version`, `hash` |
| 44 s | accounts.google.com `/ListAccounts` | Asks which Google accounts are signed in. Nobody was. | `gpsia`, `source`, `json`, `laf` |
| 44 s | www.google.com `/async/folae` | Checks whether this profile is eligible for Google's AI Mode (Chromium `aim_eligibility_service.cc`). `client_country` is the Windows region setting on a first start (United States on this test PC). From a later start it is the country Google's server returned with the feature-test list: Canada. | `async`, `udm`, `client_locale`, `client_country` |
| 91 s | clientservices.googleapis.com `/uma/v2` | The usage report (what the ticked box on the download page is about) | `client_id`, `session_id`, `system_ram_mb`, `cpu.vendor_name`, `cpu.num_cores`, `gpu.vendor_id`, `gpu.device_id`, `primary_screen_width`, `primary_screen_height`, `motherboard.manufacturer`, `motherboard.model`, `motherboard.bios_version`, `antivirus_product.product_state`, `application_locale`, `time_zone_offset_from_gmt_sec`, about 2,500 `histogram_event` entries |
| 136 s | safebrowsing.googleapis.com `/v5/hashLists:batchGet` | Downloads Google's Safe Browsing list of known dangerous sites | `$req`, `$ct`, `key` |

Notes:
- Google says its updater doesn't need an ID for each install and doesn't let Google match one install's update checks over time. The `requestid` and `sessionid` I saw were different with every check. The install date stayed the same.
- Google's help page says the usage report's `client_id` is random and that you get a new one each time you turn the setting off or on. In round two it stayed the same from before the reopen to after it.
- The first usage report has no country field. Its time offset is 0 because the test PC's clock ran on UTC.

Round two:

| Step | What I did | What I saw in the next 5 minutes |
|---|---|---|
| Clicked through | "Stay signed out", then "No thanks". Nothing else changed. | 12 requests: 11 for the Google start page, plus 1 Domain Reliability error report (`accounts.google.com/domainreliability/upload`), which Chromium sends only when usage statistics are on. No usage report. |
| Opened again | Closed Chrome and opened it again, nothing changed | 4 usage reports at about the one-minute mark, same `client_id` as before |
| Switch off | Turned off "Help improve Chrome's features and performance", reopened | 0 usage reports. Everything else still there: update checks, feature-test list, the `/async/folae` request, the account check, the start page, models, Safe Browsing. |

What I didn't see: anything to another company, a country field in the first usage report (on the second start one report had `translate_event.country`, which Chromium's schema calls the stored country from Google's variations service), anything still running a minute after close. I couldn't read Chrome's separate updater program (`updater.exe`).

## Edge

- **Version:** 158.0.4370.45
- **Installer:** none. It came with Windows. Its own updater brought it to this version before I made the clean snapshot.
- **First screen:** "Make Microsoft Edge your own" (pick a colour theme). Left alone.

Messages in the first run, nothing touched:

| When | Server | What it is | Field names |
|---|---|---|---|
| 15 s | config.edge.skype.com `/config/v1/Edge/...` | Asks Microsoft which features to switch on. Microsoft calls the ID "a resettable identifier that's unique to your browser". | `clientid`, `sessionid`, `installdate`, `devicefamily`, `osname`, `osver`, `osarch`, `deviceform` |
| 17 s on, 14 times | edge.microsoft.com `/componentupdater/api/v1/update` | Update checks for Edge's parts | `hw.physmemory`, `hw.avx`, `hw.sse` (and the other `hw.sse*` flags), `os.version`, `domainjoined`, `installdate`, `requestid` |
| 17 to 94 s | clients2.google.com `/service/update2/crx`, clients2.googleusercontent.com, www.googleapis.com `/chromewebstore/v1.1/items/verify` | 3 requests to Google: Google Docs Offline from Google's Chrome Web Store, fetched and checked (I installed no extension) | `os`, `arch`, `prodversion`, `lang`, `x`; verify: `ids`, `hash` |
| 41 s | ntp.msn.com, assets.msn.com | Edge's start page with Microsoft's news, loaded behind the theme screen I never answered: about 150 requests | news feed request carries `memory`, `activityId`, `ocid` |
| 42 and 44 s | sb.scorecardresearch.com `/b`, `/b2` | ScorecardResearch, Comscore's audience-measurement service (Full Circle Studies, Inc.), loaded by the news page | `c1`, `c2`, `c7`, `c8`, `c9`, `cs_fpid` |
| 43 s | browser.events.data.msn.com `/OneCollector/1.0` | The news page reporting back about itself | `mktgeoCountryCode` (country, marked `reason=RevIP:ca`: an IP lookup on Microsoft's side), `geoSubdivision` (province), `geoCityCf` and `geoCountryCf` (one-digit confidence scores; no city), `loc.tz` (the PC's offset; the test PC ran on UTC), `installId`, `localId`, `clientId`, `muid`, `afdMuid`, `cpu`, `deviceMemory`, `screenSize`, `isSignedIn` |

Notes:
- The country in the news report comes from an IP lookup on Microsoft's side, and the page sends it back in its report. Microsoft says it uses "a scrubbed version of your IP address" to tailor the news to your general region.
- Readable requests in 5 minutes: 189.

Round two:

| Step | What I did | What I saw in the next 5 minutes |
|---|---|---|
| Clicked through | 5 welcome screens, no sign-in. The last screen had two switches already on ("Personalize your Microsoft experiences" and "Bring recent data from other browsers"). I left them on. | Edge opened its own welcome page |
| Opened again | Closed Edge and opened it again, nothing changed | News page on screen. 67 reports to browser.events.data.msn.com. |
| Switch off | Turned off "Allow Microsoft to save your browsing activity..." (Settings › Privacy, search, and services), reopened | The same 67 reports; every news-page ID was new (`clientIdReason: NewClientIdAssigned`; the reopen before had `ValidClientIdFromCookie`). Microsoft describes this switch as personalization with your browsing history when you're signed in, not as control of these reports. |
I never visited a website, so this test only shows the start page. On that page, the personalization switch didn't stop the reports. Microsoft's own news setting is on the start page; I don't have a clean test of it.

What I didn't see: a device-wide ID in the update checks I could read.

## Firefox

- **Version:** 161.0.1
- **Installer:** https://download-installer.cdn.mozilla.net/pub/firefox/releases/161.0.1/win64/en-US/Firefox%20Setup%20161.0.1.exe , installed with `/S`.
- **First screen:** "Welcome to Firefox", with a Continue box. Left alone.
- **12 of its 40 connections went to Google.** Every one of them was a download.

Messages in the first run, nothing touched:

| When | Server | What it is | Field names |
|---|---|---|---|
| before the test | incoming.telemetry.mozilla.org | Firefox's installer (setup.exe) contacted Mozilla's report address while installing, 80.9 s before the test began. Mozilla documents an "install" ping sent as the installer exits. Not readable. | not readable |
| 9 s | location.services.mozilla.com `/v1/country` | Asks Mozilla which country the PC is in. Mozilla says it uses this to pick the right default search engine. The `key` is the same in every install. | `key` |
| 16 s | aus5.mozilla.org `/update/6/Firefox/...` | Update check. The Windows version, a processor feature and the memory are written into the address. Mozilla's bug tracker says the memory was added to help move people from 32-bit to 64-bit Firefox. | `ISET`, `MEM` (in the address), `force` |
| 41 to 49 s | update.googleapis.com, www.google.com, edgedl.me.gvt1.com, dl.google.com | Downloads Widevine, a plugin from Google that streaming sites need for protected video | `response`, `x`, `acceptformat`, `updaterversion`, `os`, `arch`, `os_arch` |
| from 45 s | private.canadianshield.cira.ca `/dns-query` | Website lookups sent over an encrypted connection to CIRA Canadian Shield. I didn't turn this on. Mozilla's settings switch it on by default in the US, Canada, Ukraine and Russia; in Canada the partner is CIRA. | `dns` |
| 80 s | safebrowsing.googleapis.com `/v5/hashLists:batchGet` | Downloads Google's list of dangerous sites | `key`, `names`, `version` |
| in the 5 minutes | ciscobinary.openh264.org | Downloads the OpenH264 video codec, which Cisco provides | none (a file download) |

Notes:
- The burst of YouTube and Google names on the list is Firefox testing the network for parental controls and safe-search filters before it turns on the encrypted lookups. Those were lookups only: Firefox made no connection to those names.
- Mozilla said in 2021 that users in Canada would see a panel to approve or opt out of the encrypted lookups. In my runs, where I never opened a site myself, it never came up, in the first run or in round two.
- No report from the browser in the untouched 5 minutes. In round two the reports started 1.8 s after Continue on the welcome box, so Firefox holds them until then.

Round two (a second recording of the full round; the video uses this one):

| Step | What I did | What I saw |
|---|---|---|
| Clicked through | "Continue" on the welcome box (it says that by continuing, Firefox sends diagnostic and interaction data to Mozilla; the same box has a "Manage diagnostic and interaction data" option, which I left closed), then "Skip this step" three times and "Start browsing" | First report to incoming.telemetry.mozilla.org 1.8 s after Continue, and about 30 in two minutes. Report kinds in my first round-two recording included messaging-system, addons, events, nimbus-targeting-context, usage-reporting, newtab and health. The start page had sponsored tiles and a weather card for my location (covered in the video). A Windows Settings window opened by itself right after the last welcome screen; when it loaded in a test run, it was the page for making Firefox the default browser. |
| Opened again | Closed Firefox and opened it again, nothing changed | Firefox opened a "Donate to Mozilla Foundation" page (www.firefox.com) in a tab I didn't ask for. That page sent one hit to www.google-analytics.com `/g/collect`. 15 reports to incoming.telemetry.mozilla.org in 5 minutes. |
| Switches off | Turned off "Send technical and interaction data to Mozilla" and "Send daily usage ping to Mozilla", reopened | No reports I could read. One request still went to Mozilla's report address: `/deletion-request`, a request to delete what was already sent (the browser's own deletion request goes at the moment you untick, which fell between two recordings). |

## Brave

- **Version:** 1.100.59 (Chromium 158)
- **Installer:** https://github.com/brave/brave-browser/releases/download/v1.100.59/BraveBrowserStandaloneSetup.exe , installed with `/silent /install`.
- **First screen:** "Privacy. By Default." welcome page. Left alone.
- **In this run, it sent nothing for 57 seconds** (a practice run of the same version started at about 21 s). Everything readable went to Brave's own servers.

Messages in the first run, nothing touched:

| When | Server | What it is | Field names |
|---|---|---|---|
| from 57 s | go-updater.brave.com, componentupdater.brave.com | Update checks. The hardware section is there, and empty. | `hw` (empty), `os.platform`, `os.version`, `os.arch`, `installdate`, `requestid`, `sessionid` |
| 59 s | usage-ping.brave.com `/1/usage/brave-core` | Daily usage ping. Says this copy is in use and when it was installed, and counts searches by engine (counts, not the searches). Brave says it holds no personal data. On by default. | `platform`, `channel`, `version`, `daily`, `weekly`, `monthly`, `first`, `woi`, `dtoi`, `ref`, `braveSearch`, `googleSearch`, `otherSearch`, `staleSearch` |
| 105 s and 292 s | collector.bsg.brave.com | Product analytics (P3A). Encrypted by design (Brave's STAR: readable only once enough people send the same answer), so I couldn't read it. Brave describes it as things like roughly how many tabs are open and which features are on. On by default; the welcome screens ask about it with the box already ticked. | not readable |
| 202 s | safebrowsing.brave.com | Google's list of dangerous sites, fetched through a Brave server. Brave says that keeps your IP address away from Google. | `$req`, `$ct`, `key` |

What I didn't see: hardware details or a location field in what I could read, or anything sent straight to another company. Brave says its P3A reports can include a two-letter country code (not readable here), so the board marks location Not Observed. Brave's updater code declares the same hardware fields as Chrome's, and its 3 update checks weren't readable, so the board marks hardware Not Observed too. Brave's settings have switches for both reports ("Automatically send daily usage ping to Brave" and "Allow privacy-preserving product analytics (P3A)"). I didn't test them.

What I couldn't read: Brave's updater program (3 connections to updates.bravesoftware.com) and 9 more update connections.

## Opera GX

- **Version:** 140.0.6074.73
- **Installer:** https://get.geo.opera.com/pub/opera_gx/140.0.6074.73/win/Opera_GX_140.0.6074.73_Setup_x64.exe , installed with `/silent /allusers=1 /launchopera=0 /setdefaultbrowser=0 /desktopshortcut=1`.
- **It started itself while it was still installing,** about a minute and a half before my 5 minutes began, even with `/launchopera=0` (started by its Browser Assistant). The browser made no connections then; the installer and Browser Assistant made 5 encrypted connections to Opera that I couldn't read.
- **First screen:** "Make Opera GX Yours" (themes and sounds). Left alone. It asks no privacy questions.

Messages in the first run, nothing touched:

| When | Server | What it is | Field names |
|---|---|---|---|
| 12.6 s | merchandise.opera-api.com and other opera-api.com addresses | Tells Opera its country, language and test group. The addresses asked are `/api/v2/partner-rules`, `/api/v1/search-ads/keywords` and `/api/v1/game-deals/suggestions`. | `country`, `language`, `ab_bucket` |
| 12.8 s | sd-images.operacdn.com | Downloads keyword lists named for shopping, travel and games (the games list has names like Roblox, Fortnite and Valorant) | list names only |
| several | Opera's speed dial, feature and teaser servers | A field named `uuid` in 4 requests: the two speed dial requests share one value, and the feature and teaser servers each got a different one. Opera doesn't say what they are. | `uuid` |
| 19.8 s | www.temu.com, crunchyroll.com | The browser fetched Temu's and Crunchyroll's home pages and site icons in the background (no cookies sent), before its window was on screen. Opera says some start-page tiles are ads from partners; it doesn't say these two are. | none (page loads) |
| by itself | gxcorner.games, proxy.gxcorner.games | GX Corner, Opera's gaming news page, loaded by itself: about 130 of the 276 requests | none listed |
| from 73 s | update.googleapis.com | Update checks for some of its parts, sent to Google, with the same memory and processor details Chrome sends | `hw.physmemory`, `hw.sse` (and the other `hw.*` flags) |

I couldn't find the partner rules, search ads keywords, game deals or keyword lists explained in Opera's privacy statement. Opera does say the browser is ad-supported (its EULA, section 7), that some Speed Dials are partner ads and that you can turn Speed Dial suggestions off, and it documents Continue On, whose configuration this run fetched.

What I couldn't read: Opera's updater program.

## DuckDuckGo

- **Version:** 0.183.2.0
- **Installer:** the app package `DuckDuckGo_0.183.2.0.msixbundle` from DuckDuckGo's own update server (staticcdn.duckduckgo.com), signed "Duck Duck Go, Inc.", installed with Windows' `Add-AppxPackage`.
- **First start:** a blank "Loading..." tab for the whole 5 minutes, every time I tried on this test PC. I don't know why, and I don't know whether it happens on a normal PC. So I closed it, waited a minute, opened it again and measured that second start, untouched. It showed its Welcome page within a minute.

Messages on the second start:

| When | Server | What it is | Field names |
|---|---|---|---|
| 0.8 s on | staticcdn.duckduckgo.com, improving.duckduckgo.com, duckduckgo.com | Its main program's connections. They use Windows' own encryption, which saves no keys, so I couldn't read them. | not readable |
| 9.9 s on, 15 times | gclient-browser.duckduckgo.com `/service/update2/json` | Update checks for its engine's parts: memory and processor details, Windows version | `hw.physmemory`, `hw.avx`, `hw.sse*`, `os.version`, `domainjoined`, `installdate`, `requestid`, `sessionid` |
| 63.6 s on | edgedl.me.gvt1.com | Windows' download service (BITS) fetching those parts from a Google download server: 26 connections, 17.2 MB | file downloads |

Even the stuck first start connected: 27 connections to the same DuckDuckGo names and 4 readable update checks.

What I didn't see: a stable ID or a location field in what I could read. What I couldn't read: DuckDuckGo.exe and its updater.

## Zen

- **Version:** 1.25b (built on Firefox 161.0)
- **Installer:** https://github.com/zen-browser/desktop/releases/download/1.25b/zen.installer.exe , installed with `/S`.
- **First screen:** Zen's own welcome page and privacy policy, opened as web pages from zen-browser.app.

Messages in the first run, nothing touched:

| When | Server | What it is | Field names |
|---|---|---|---|
| 12.5 s | location.services.mozilla.com `/v1/country` | Country lookup, same as Firefox | `key` |
| 26 to 38 s | zen-browser.app `/cdn-cgi/rum`, static.cloudflareinsights.com | Zen's welcome page loads a Cloudflare script and reports page-load timings back | `pageloadId`, `siteToken`, `location` (name seen; value not shown) |
| from 36 s | private.canadianshield.cira.ca `/dns-query` | Encrypted website lookups to CIRA Canadian Shield, same as Firefox | `dns` |
| 44 s | updates.zen-browser.app | Zen's update check. No hardware in it. | `force` |
| 49 s | incoming.telemetry.mozilla.org `/submit/firefox-desktop/usage-reporting` | A daily usage report to Mozilla, sent before I clicked anything. Mozilla describes `profile_id` as "A UUID uniquely identifying the profile, not shared with other telemetry data." The ping carries no client ID. | `usage.profile_id`, `usage.profile_group_id`, `usage.distribution_id`, `usage.first_run_date`, `usage.windows_user_profile_age_in_days`, `usage.windows_build_number`, `usage.os`, `usage.os_version`, `usage.app_build`, `usage.app_display_version`, `usage.app_channel`, `usage.is_default_browser`, `usage.windows_backup_enabled`, `browser.engagement.uri_count` |
| 50 to 57 s | update.googleapis.com, dl.google.com, edgedl.me.gvt1.com | Widevine video plugin from Google, same as Firefox | `x`, `os`, `arch`, `os_arch` |
| 53 s | ciscobinary.openh264.org | OpenH264 video codec from Cisco | none (a file download) |
| 135 s | safebrowsing.googleapis.com `/v5/hashLists:batchGet` | Google's list of dangerous sites | `key`, `names`, `version` |

Zen's privacy policy says it tries to switch off all of Firefox's telemetry and that it may have missed some. Firefox, untouched, held its usage report back until I clicked Continue. Zen sent one at 49 seconds.

What I didn't see: hardware details (every Zen check was readable), or anything still running a minute after close (measured in a short extra run).

## LibreWolf

- **Version:** 161.0-1
- **Installer:** https://dl.librewolf.net/librewolf/161.0-1/librewolf-161.0-1-windows-x86_64-setup.exe , installed with `/S`.
- **First screen:** a new tab. No welcome screen. It installs the uBlock Origin ad blocker by itself.
- **58 of its 74 requests went to Mozilla.** None of them carried a body.

Messages in the first run, nothing touched:

| When | Server | What it is | Field names |
|---|---|---|---|
| throughout | firefox.settings.services.mozilla.com, firefox-settings-attachments.cdn.mozilla.net, content-signature-2.cdn.mozilla.net | Security lists and other lists from Mozilla. LibreWolf's FAQ says it keeps these connections on purpose. | none (downloads) |
| 21 s on | addons.mozilla.org, services.addons.mozilla.org, versioncheck-bg.addons.mozilla.org | Downloads uBlock Origin and checks add-ons for updates | none (downloads) |
| 89 s | aus5.mozilla.org `/update/3/SystemAddons/...` | Built-in add-on check. Windows version in the address, no processor or memory. | none |
| 100 to 133 s | ublockorigin.github.io, raw.githubusercontent.com, curbengh.github.io, malware-filter.gitlab.io, cdn.jsdelivr.net, ublockorigin.pages.dev, pgl.yoyo.org, publicsuffix.org, librewolf.dev | The ad blocker's block lists, from places like GitHub, GitLab and Cloudflare | none (downloads) |

What I didn't see: a country lookup, a usage report, anything to Google, or the update check that carries memory and processor details. Everything was readable, so its empty boxes are "No".

One trade-off: with its Windows installer, LibreWolf doesn't update itself unless you tick an option in the installer ("LibreWolf WinUpdater", then "Schedule Automatic Updates"), and those options are off by default. My silent install left them off: no update task was added.

## What stays behind

| Browser | Memory after 5 minutes | Still running a minute after close | Added to Windows by the installer |
|---|---|---|---|
| Chrome | 127 MB | Nothing | Google Updater Service and Google Updater Internal Service (keep Chrome up to date), Google Chrome Elevation Service (Google: repairs the updater; also protects saved cookies), 1 update task that runs at sign-in and every hour (the updater checks at most every 5 hours) |
| Edge | 179 MB (round two, first window, untouched) | 7 Edge programs restarted 1.6 to 2.9 s after the close and made 18 connections, all from those programs; its updater, running since before Edge was opened, made none. That is startup boost, on as shipped. With startup boost off, no Edge program came back. | Came with Windows: 2 update services, an elevation service, 2 update tasks |
| Firefox | 370 MB | Nothing | Mozilla Maintenance Service (lets updates skip the Windows permission prompt), a daily task, Firefox Default Browser Agent (Mozilla: collects which browser is your default) |
| Brave | 145 MB | Browser gone. The updater, started by Windows during the test, was installing a 29 MB download from Brave's update server; no connections. | Brave Update Service (2), Brave Elevation Service (Brave: only installs Brave VPN after you buy it), 2 update tasks (sign-in and daily, and hourly; Brave: checks every 5 hours) |
| Opera GX | 352 MB | Nothing at 60 s; its updater contacted autoupdate.opera.com twice, 6 s after the close (not readable) | 2 update tasks, and Browser Assistant, which starts with Windows. Opera's own description is that it shows notifications promoting the browser; it has a switch, "Display promotional notifications". |
| DuckDuckGo | 527 MB (second start; 331 MB in the stuck first start) | DuckDuckGo.exe and 9 DuckDuckGo.WebView.exe, all from the second start; no connections | A startup task, DuckDuckGo Startup Boost, off in this test; 3 firewall rules named DuckDuckGo |
| Zen | 456 MB | Nothing (short extra run) | The same Mozilla Maintenance Service as Firefox, its own daily task (Zen Default Browser Agent) |
| LibreWolf | 455 MB | Nothing | None |

Memory = private working set of all the browser's programs, measured between 290 and 322 seconds after launch, with whatever the browser had opened by itself (for example Opera GX's GX Corner and Speed Dial, Edge's news page, loaded behind its welcome screen).

The Edge row comes from a later run on a fresh copy of the test PC (r3_edge_controls), in which I had clicked through Edge's settings before closing it: once with startup boost on as shipped, once with it off. Round two's close (after the welcome screens and two reopens) gave the same picture: 7 Edge programs and the updater, 21 connections. Two untouched closes of Edge didn't work (in the first run the close found no window, in a later run a window stayed open after the close), so neither is used.

## How I tested

1. **Test PC:** a Windows 11 virtual machine (build 26300) with 6 GB of memory, 4 processor cores and a 1280 x 720 screen, on its own private network behind a small Linux router. Its clock ran on UTC, and its Windows region was left at the default (United States), which shows up in a few messages.
2. **Clean start:** I made one clean snapshot and reset to it before every browser. Before the snapshot: Edge updated by its own updater, Windows updates paused with Windows' own pause button, and the network left quiet for 5 minutes. For every recording after the first round, I also stopped the Windows Update services after each reset (UsoSvc, wuauserv, TrustedInstaller), because otherwise Windows Update work slowed the test PC down after a reset.
3. **What the router logs:** every name the PC looks up and every server name it connects to. The router used a public DNS server that blocks nothing (my own home DNS blocks ads and telemetry names, so it would have hidden things). Firefox's and Zen's encrypted lookups to CIRA (DNS over HTTPS) don't pass through it, so those names aren't in the list on the right of the screen.
4. **Reading the messages:** I set the `SSLKEYLOGFILE` environment variable for the whole PC. Chromium- and Firefox-based browsers then write their own session keys to a file, and Wireshark's command-line tool (`tshark`) uses those keys to open the captured traffic. No certificate was added and nothing was changed on the way. Some of Chrome's messages travel over HTTP/3, so I rebuilt those from the QUIC streams. Chrome's usage report was decoded with Chromium's public `.proto` files.
5. **Install:** each browser from its maker's own installer (links above), run silently. None was made the default browser. Nothing else was installed. The capture starts before the installer runs, so traffic during the install is seen too.
6. **The 5 minutes:** they start when the browser is launched. I touched nothing. Counts are readable requests sent by the browser's own programs in those 300 seconds. Windows' own programs and the browser's updater aren't counted. The live list in the video shows the whole PC, Windows included.
7. **After close:** I closed every window like a user, waited 60 seconds, then listed the programs still running and the connections they made.
8. **Added to Windows:** services, scheduled tasks and startup entries, compared before and after the install; for DuckDuckGo also its package manifest and firewall rules.
9. **Round two (Chrome, Edge, Firefox):** four 5-minute windows in one recording: untouched, after clicking through the welcome screens (never signing in, importing or setting a default), after closing and reopening with nothing changed, and after turning the switch off and reopening. Then a final close and 60 seconds.
10. **Extra runs, each named where it is used:** Chrome with the download-page box unticked (a separate install); Edge's startup boost on and off (run r3_edge_controls); DuckDuckGo's second start (run r1_duckduckgo_d); Zen's after-close check (a short extra run: opened, left 60 seconds, closed, because in its 5-minute runs the window didn't close on time). Some browsers needed a second take before a clean one: the board uses one recorded run per browser.
11. **Privacy:** values that would locate me (IP address, province) are covered. IDs, dates and hardware values from the lab PC are shown, because the lab PC is deleted after the test.

Versions tested: Chrome 158.0.8127.108, Edge 158.0.4370.45, Firefox 161.0.1, Brave 1.100.59, Opera GX 140.0.6074.73, DuckDuckGo 0.183.2.0, Zen 1.25b, LibreWolf 161.0-1. Recorded on 2 and 3 December 2026, in Canada.

## Limits and what I couldn't read

- One test PC, one version of each browser, recorded over two days, in Canada. Another country, another day or another version can give different results. Mozilla switches the CIRA lookups on by default in Canada, so outside Canada Firefox and Zen may behave differently there.
- Five minutes is short, and nothing was clicked. Firefox, untouched, sent no reports: it waits for the Continue click on its welcome box (round two).
- Firefox's installer sends Mozilla an "install" ping as it exits (seen in all three Firefox runs as a connection to incoming.telemetry.mozilla.org before the 5 minutes; not readable). Zen's and LibreWolf's installers sent nothing.
- I installed silently from the makers' installers. A normal click-through install could set some things differently.
- Programs that don't save their keys: Chrome's updater (`updater.exe`), Brave's (BraveUpdate), Opera's updater, installer and Browser Assistant, DuckDuckGo's main program and updater, and Firefox's installer. For those I only saw which servers they contacted.
- Brave's product analytics are encrypted inside the message, so only Brave's own description is given.
- Firefox also sends encrypted requests through Mozilla's relay (mozilla-ohttp.fastly-edge.com). They're encrypted end to end, so I can't tell what's in them. With both switches off there were 10 of them in 5 minutes, against 6 in the 5 minutes before.
- Firefox started a small sending program (`pingsender.exe`) about 2 seconds after I closed it, between recordings, so its message wasn't captured. The deletion request Firefox sends at the moment you turn the switch off also fell between two windows.
- Some of Edge's connections to edge.microsoft.com (7) couldn't be read.
- I didn't check whether Edge's region value was correct.
- I couldn't find out what Opera's `uuid` field is, or what improving.duckduckgo.com receives.
- Edge's after-close result comes from closes in later runs, after clicking, because both untouched closes didn't work (see "What stays behind").
- DuckDuckGo's row comes from its second start, because its first start never loaded on this test PC.
- Zen's "still running after close" comes from a short extra run.
- The unticked-box result for Chrome is one run, and in it Chrome's window stayed in the background behind Edge.
- I never visited a website in any run. This shows what a browser does on its own, not what it does while you browse.
