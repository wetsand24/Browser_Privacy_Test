# Vivaldi: what it sent before I clicked anything

Many of you asked me to run Vivaldi through the same test as the 8 browsers in my [main test](README.md). The Short only had room for the main finding, so this page covers the rest: how I tested it, what was in each message, which switches I turned off, what Vivaldi says about it on its own pages, and what I didn't test.

## What I found

Vivaldi sends its own server a message with an ID for your install, along with the screen size and the week it was installed. Vivaldi's privacy policy calls this "a unique user ID" and says it's used to count active users and where they are. I couldn't find a setting to turn it off, and Vivaldi's help page says they tried counting users without the ID, found the numbers were more accurate with it, and are sticking with it.

It also sends Google's update server the same update check that Chrome sends, with how much memory the PC has, which processor features it has and whether any parts need updating. There's no ID in that one.

Right after it opens, it downloads a list of sponsored suggestions for your country, which Vivaldi calls Direct Match, and the server works out the country from your IP address.

In its favour, the ad and tracker blocker is on from the first start, and a minute after I closed it, nothing was left running.

For comparison, Chrome sends an ID too, but it's inside a much bigger usage report, and one switch in Chrome turns that report off.

## On the board

I scored it with the same five boxes and the same rules as the [main board](README.md#the-board), from the first start with nothing touched:

| Browser | Unique Install ID | Hardware Details | Location Lookup | Requests To Third Parties | Processes Running After Exit | Yes Total |
|---|---|---|---|---|---|---|
| Vivaldi | Yes | Yes | Yes | Yes | No | 4 |
| Chrome (for comparison) | Yes | Yes | Yes | No | No | 3 |

Two notes before comparing the totals. The only box where the two are different is Requests To Third Parties, and that comes from Vivaldi talking to Google (the update checks, Safe Browsing and a time check) and to Let's Encrypt. Chrome sends the same update check, but Google makes Chrome, so for Chrome it doesn't count as a third party.

A Yes also doesn't tell you how much was sent. Chrome's ID is inside a big usage report with the memory, processor, graphics card, screen, motherboard and about 2,500 usage counters, and you can turn that report off with one switch. Vivaldi's ID message is small, but I didn't find a switch for it.

For Location Lookup, Vivaldi's server picked the sponsored list for my country (Canada) from my IP address, and the browser itself didn't send a location. Chrome got its Yes the same way, from Google's reply naming my country.

When you close Vivaldi it asks "Confirm exit". I clicked OK, as most people would, and started the one-minute wait from there.

## How I tested it

The test PC is a virtual machine, not my own PC, and I reset it to the same clean snapshot before every run. I installed Vivaldi 8.3.4191.52 with the official installer, opened it and didn't touch anything for 5 minutes while a second computer recorded every message the test PC sent. The browser saves its encryption keys on the test PC, so I could open the messages and read what was inside them, not only which server they went to.

After the 5 minutes, in the same recording, I clicked through the welcome screens, closed it and opened it again, turned the switches off, opened it again, and finally closed it and waited a minute to see if anything kept running.

It's the same method I used for Chrome, Edge and Firefox. To make sure the lab still behaved the same, I ran Chrome again on the same day, and it went to the same servers with about the same number of messages as the Chrome run in the video.

My IP address is covered in everything I posted. The country isn't, because I'm in Canada and that's what Vivaldi's server picked. The ID you see is from the test PC, which gets deleted.

## Message 1: Google's update check

Vivaldi is built on Chromium, which is the same open-source base Chrome uses, and like Chrome it uses Google's update server to keep some of its parts up to date.

It went to `update.googleapis.com` `/service/update2/json`, the first one 3.1 seconds after it opened. There were 11 in the 5 minutes, 2 of them real update checks and the rest reports that a part was downloaded or installed.

| Field | Value on my test PC | What it means |
|---|---|---|
| `hw.physmemory` | 6 | the PC has 6 GB of memory |
| `hw.avx`, `hw.sse`, `hw.sse2`, `hw.sse3`, `hw.ssse3`, `hw.sse41`, `hw.sse42` | true | which processor features it has (yes/no flags, no model name) |
| `os.version` | 10.0.26300.9457 | the Windows version |
| `apps` / `updatecheck` | | asks whether any of these parts need an update |

I put Vivaldi's message next to Chrome's from the main test, and the memory and processor fields and their values are identical. Chrome's has a bit more (its device type and some details about its updater). Neither one has an ID that stays with the install, because `requestid` is new for every check and `sessionid` only lasts until the browser closes.

Turning off Google's "Phishing and Malware Protection" (Safe Browsing) didn't stop these update checks, and nothing in Vivaldi's settings says it would.

## Message 2: Vivaldi's ID message

This one went to `update.vivaldi.com` `/rep/rep` 6.5 seconds after it opened, with nothing clicked. That's from the second run, which is the install where I later turned every switch off. The first run sent the same message at 6.4 seconds with a different ID.

| Field | Value on my test PC | What it means |
|---|---|---|
| `uid` | 6464BD9D2E7440F0 | an ID for this install |
| `screen_width`, `screen_height` | 1280, 720 | the screen size |
| `version` | 8.3.4191.52 | the Vivaldi version |
| `installation_year`, `installation_week` (+ `earliest_installation_...`) | 2026, 49 | the week it was installed |
| `architecture`, `ua` | x86_64, browser + Windows version | the processor type (no model) and the browser's standard ID string |
| `action_name` | FirstRun | this is the first start |

This is what Vivaldi says about it in its privacy policy:

> "When you install Vivaldi browser ("Vivaldi"), each installation profile is assigned a unique user ID that is stored on your device. Vivaldi will send a message using HTTPS directly to our servers located in Iceland every 24 hours containing this ID, version, cpu architecture, screen resolution and time since last message."

> "The purpose of this collection is to determine the total number of active users and their geographical distribution."

And from its help page "How we count our users":

> "We have concluded that the numbers we get using a unique id are more accurate, so we are sticking with it at the moment."

I went through every settings page (Settings > Display All) and didn't find a switch for it, and Vivaldi's own pages don't list one either. Vivaldi's source code describes the feature as "This feature cannot be disabled." That's from version 7.7 on an unofficial mirror, and I tested 8.3. The places I didn't search are the "Update Settings" dialog, `vivaldi://flags` and the command-line options.

The ID doesn't look like it's made from the hardware. I did five installs on the same freshly reset test PC and got five different IDs, so it looks random.

After I turned the switches off and opened Vivaldi again, the same ID went out again about 3 seconds in (2.9 s in the first switch run, 3.0 s in the second). There's more on that further down. I didn't test the days after.

## Sponsored suggestions for my country (Direct Match)

When you type a brand name in Vivaldi's address bar, for example "amazon", Vivaldi can suggest that brand's website right away. Vivaldi calls this Direct Match, and the privacy policy calls it "Direct match sponsorship". Vivaldi's help page (https://help.vivaldi.com/desktop/navigation/what-is-direct-match/) says:

> "Vivaldi checks a locally stored file to see if there's a match."

> "clicking a suggestion might involve a third-party affiliate network"

> "by clicking on these suggestions, you're supporting Vivaldi's ongoing development"

> "What you type stays private—it's not tracked, stored, or sent to anyone, including us."

So the list of brands is stored on your PC, and when you click one of these suggestions it can go through a partner link that makes money for Vivaldi.

In my test, 3.2 seconds after it opened, Vivaldi asked `downloads.vivaldi.com` for a file called `directmatch.json`. The server answered with a 303 redirect to the same file with my country code on the end (`directmatch.json.CA`, CA being Canada), and Vivaldi downloaded that one. The address the browser asked for had no country and no parameters in it, so it was the server that worked out the country from my IP address. I didn't type anything during the test, so nothing I typed could have been sent, and since the list is downloaded ahead of time, the matching happens on the PC. The country it picked was Canada, which is where I actually am, even though the region in Windows was set to United States.

Vivaldi's privacy policy says:

> "To determine the availability of the Direct match sponsorship in your country, Vivaldi AS uses a local GeoIP database to determine your country, based on your IP address. This is only done if Direct match is used, and the IP address is discarded immediately."

## Every server it talked to in the first 5 minutes

This is the first start with nothing touched (lab run r2_vivaldi). The messages in the Short come from three lab runs of the same test, and all three are in the message reports. Only two kinds of messages had information about the PC or the install, the Google update checks and Vivaldi's ID message, and everything else was a download.

| Server | Requests | What it was |
|---|---|---|
| vivaldi.com | 58 | Icons for the bookmarks Vivaldi comes with (`/bookmark/images/...`) |
| downloads.vivaldi.com | 57 | Ad and tracker block lists (EasyList, EasyPrivacy, regional lists, DuckDuckGo's tracker list, Brave's URL-cleaning lists, Vivaldi's own), search engine lists, and the sponsored suggestions list |
| update.googleapis.com | 11 | Google update checks and "part downloaded" reports, each with the memory and processor fields (Message 1) |
| update.vivaldi.com | 1 | Vivaldi's ID message (Message 2) |
| mimir2.vivaldi.com | 1 | The list of languages Vivaldi's built-in translator supports (`/list/languages.json`, nothing attached) |
| safebrowsing.googleapis.com | 1 | Google Safe Browsing's list of dangerous sites |
| clients2.google.com | 1 | Asks Google for the correct time (`/time/1/current`) |
| edgedl.me.gvt1.com | 1 | Google's download server for a browser part (Windows' own download service fetched the other parts from it for Vivaldi) |
| yr2.c.lencr.org | 1 | Let's Encrypt's list of cancelled certificates (`/61.crl`), fetched by Vivaldi's update program, nothing attached |

There was 1 connection from Vivaldi's update program to update.vivaldi.com that I couldn't read, because the update program doesn't save its keys, and 7 connections from the browser to downloads.vivaldi.com that I couldn't read either (I didn't check why). I didn't count Windows' own programs, except where Windows' background download service fetched browser parts for Vivaldi. The recording also doesn't keep the request headers, so I couldn't see things like the language setting in any message.

The installer didn't add any services, startup entries or scheduled tasks. On the first start Vivaldi added one daily scheduled task, `VivaldiUpdateCheck`, which runs its update program.

## The switches I turned off

Vivaldi has two places with a Direct Match box. The help page says to turn Direct Match off on desktop in Settings > Search > Allow Search Suggestions > "Enable Direct Match". The second place is in Settings > Address Bar, in the list of what the address bar suggests, where there's "Direct Match" and under it "Prioritize Direct Match". I ran the whole test a second time with all of them turned off.

This is what I turned off in the second run, all in the recording, before closing Vivaldi and opening it again:

| Setting | Where | Before | After |
|---|---|---|---|
| Enable Direct Match | Settings > Search > Allow Search Suggestions | On | Off |
| Direct Match | Settings > Address Bar > Address Field Suggestions | Off (it had already switched off with the box above) | Off |
| Prioritize Direct Match | Settings > Address Bar > Address Field Suggestions | On | Off |
| Phishing and Malware Protection (Google Safe Browsing) | Settings > Privacy and Security > Google Services | On | Off |

And this is what happened in the 5 minutes after I opened it again:

| (second run) | First start, nothing touched | Every switch above off, opened again |
|---|---|---|
| Sponsored suggestions list for my country (`directmatch.json` -> 303 -> `directmatch.json.CA`) | yes, 3.3 s | **yes, 0.4 s** |
| Vivaldi's ID message (`update.vivaldi.com/rep/rep`) | yes, 6.5 s | **yes, 3.0 s, same ID** |
| Google update checks with memory and processor fields | yes | **yes** |
| Google Safe Browsing list download | yes (in every first start, about 2 to 5 minutes in) | **none** |

Turning off every Direct Match box didn't stop the sponsored list download, and turning off "Phishing and Malware Protection" didn't stop the Google update checks. The Safe Browsing download did stop in both switch runs, but I treat that as likely rather than proven, because even with it on, it sometimes didn't show up within 5 minutes after a restart.

From the second start on there's one more message, with or without the switches. The welcome page (vivaldi.com/getstarted) reports a page view to `vivaldi.com/rep/rep` with the screen size, the local time and the browser version. There's no ID in it, because its `_id` field is empty and its `cookie` field is just `1`, which means "cookies are on" and is the same on every PC. My message reports only list `cookie` with the ID-like fields because of its name.

In the second run the ID went out at least three times in the first 20 minutes, with the same value every time:

| When | Vivaldi's own label for the message |
|---|---|
| First start, 6.5 s | `FirstRun` |
| Closed and opened again (nothing changed), about 11 minutes after the first start, 3 s in | `FirstRun_10_min` |
| Every switch off, opened again, about 18 minutes after the first start, 3 s in | `FirstRun_60_min` |

The labels are Vivaldi's own. It sent the "60_min" one at the next start even though only about 18 minutes had passed. I say "at least" because I only recorded while the browser was open in each step. The switches made no difference to it, and it's the same ID shown under Message 2.

What I can't tell from the outside is what Vivaldi's server does with the request for the sponsored list. The privacy policy says the country lookup "is only done if Direct match is used", but it doesn't say what "used" means.

## What Vivaldi does well

The ad and tracker blocker is on from the start. The welcome screens come with "Light" picked ("Blocks most trackers and some ads"), and Vivaldi says "Vivaldi's Ad and Tracker blocker is enabled by default." (https://vivaldi.com/features/ad-blocker/). About 50 block lists were downloaded in the first 8 seconds. I didn't open any websites, so I didn't measure how well it actually blocks.

Nothing was left running after I closed it. I closed it with the X and clicked OK on the "Confirm exit" box, and a minute later there was no Vivaldi program running and 0 connections.

The ID also appears to be random rather than based on your hardware (see Message 2).

## Chrome, for comparison

Chrome's full results are on the [main page](README.md#chrome). In summary, Chrome sends Google the same update check with the same memory and processor fields. It sends an ID too, `client_id`, inside its usage report to `clientservices.googleapis.com/uma/v2`, and that report is much larger, with the memory, processor, graphics card, screen, motherboard and about 2,500 usage counters. One switch, "Help improve Chrome's features and performance", turned that report off (4 reports before, 0 after). With that switch off Chrome still sent other things, like the update checks, the feature-test list, Safe Browsing, its start page and the account check, and those are all listed on the main page.

This page doesn't rank one above the other. Both send an ID. In Chrome, one switch turns off the usage report and the ID inside it. In Vivaldi, I couldn't find a switch for its ID message. Which trade-off you accept is up to you.

## What I didn't test

- Typing. I didn't type anything, so I didn't test which suggestions Direct Match shows or what happens when you click one.
- The days after. Every run is the first hour of a new install. The policy says the ID message goes out every 24 hours, but I didn't wait days.
- Some things I've seen people claim online, like old partner links coming back from your history after Direct Match is off, and partner tags on the built-in search engines and Speed Dial. They weren't part of this test, so I'm not making any claim about them.
- Settings I saw but didn't change: "Allow Ads from Our Partners" (On), "Enable Proton VPN for Vivaldi" (shown On), "DNS to Help Resolve Navigation Errors" (On) and "Share Crash Reports" (Off).
- More runs. I ran the first start with nothing touched five times on the freshly reset PC and got the same kinds of messages each time (the counts were different). I ran the switch test twice, first with "Enable Direct Match" and the malware check off, then again with every Direct Match box off. Each switch window is one 5-minute run.
- A few connections from Vivaldi's update program, which doesn't save its keys, and request headers in general, which the recording doesn't keep.

## Sources

1. Vivaldi privacy policy: https://vivaldi.com/privacy/browser/
2. How we count our users (Vivaldi help): https://help.vivaldi.com/desktop/privacy/how-we-count-our-users/
3. What is Direct Match (Vivaldi help): https://help.vivaldi.com/desktop/navigation/what-is-direct-match/
4. Ad and tracker blocker: https://vivaldi.com/features/ad-blocker/
5. Vivaldi source code (mirror, version 7.7): https://github.com/ric2b/Vivaldi-browser
