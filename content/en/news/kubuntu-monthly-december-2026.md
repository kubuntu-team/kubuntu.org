---
title: "Kubuntu Monthly, December 2026: KubuQA needs testers, KDE news and two desktop tips"
date: 2026-12-07
draft: false
description: "The Kubuntu show goes monthly. This month: help wanted for KubuQA, where your updates stand, what KDE shipped in November, and two Plasma tips."
tags: ["podcast", "plasma", "kde", "community"]
featured_image: "/images/news/kubuntu-monthly-december-2026-youtube-thumbnail.png"
cover:
  alt: "Kubuntu Monthly, December 2026, episode 26"
---

The Kubuntu show goes monthly. This month: help wanted for KubuQA, where your updates stand, what KDE shipped in November, and two Plasma tips.

[![Watch Kubuntu Podcast episode 26 on YouTube](/images/news/kubuntu-monthly-december-2026-youtube-thumbnail.png)](https://youtu.be/Bzr5_Y4sWgE)

The Kubuntu show is now monthly, aimed at the first of each month, and a little longer. Here is episode 26 in text.

**Watch Kubuntu Podcast #26, "Kubuntu Monthly, December 2026: KubuQA needs testers, November's KDE news, and two desktop tips":** [youtu.be/Bzr5_Y4sWgE](https://youtu.be/Bzr5_Y4sWgE)

## Help wanted: KubuQA

{{< figure src="/images/news/kubuntu-monthly-december-2026-kubuqa-repo.png" title="KubuQA on GitHub" >}}

KubuQA is a Kubuntu team script that builds a test virtual machine from a few dialog boxes: it installs what it needs, fetches the ISO (using zsync to grab only what changed) and boots it. Its Current Release default still points at 24.10. If you know some Bash, pick an issue and send a pull request: [github.com/kubuntu-team/KubuQA](https://github.com/kubuntu-team/KubuQA). It is GPL 3, and small fixes are very welcome.

## Your updates

{{< figure src="/images/news/kubuntu-monthly-december-2026-plasma-workspace.png" title="plasma-workspace in the Ubuntu archive, 4 December" >}}

- **Kubuntu 26.04 LTS** received Plasma 6.6.7 as a normal update on 17 November. 6.6 is the long-term Plasma branch, so updates are bug fixes only.
- **Kubuntu 26.10** is on Plasma 6.7.5. Plasma 6.7.6 (3 November) is not in the Kubuntu archive for 26.10 yet, and there is no Plasma 6.8 backport.
- **Upgrading 26.04 → 26.10:** Ubuntu's normal upgrade feed still ends at 26.04, so the upgrader doesn't offer 26.10 yet. To move now, back up and do a fresh install. Systems with TPM-backed full-disk encryption can't make the jump yet.

## KDE in November

- **Plasma 6.8.3** (10 November), then **6.8.4** (1 December).
- **KDE Gear 26.08.3** (5 November), a bug-fix round for more than 180 apps, including a Krfb desktop-sharing fix.
- **KDE Frameworks 6.32** (13 November): Baloo can now limit a search to file names or to content.
- **KDE Gear 26.12:** beta 13 November, release candidate 27 November, final due 10 December.

## Looking ahead

- **Ubuntu 27.04 "Tenacious T-Rex"** is due 22 April 2027, with an optional Ubuntu testing week on 24 December.
- **Plasma 6.9:** Beta 1 on 19 January, final on 23 February 2027. Plasma 6.7.7, also on 19 January, is the last planned 6.7 release and, per KDE's schedule, ends support for the X11 window manager. Kubuntu 26.10 runs Plasma 6.7 on Wayland by default: if you still lean on X11, now is a good time to try Wayland and report what breaks.

## kubuntu.org and the community

Alison Pinto's three pull requests for this website are merged: a hamburger menu for phones, a tidier footer, and CSS download buttons that replace the old images. A proposal to make it clearer which releases are LTS and which get the newest Plasma is still open: [issue #130](https://github.com/kubuntu-team/kubuntu.org/issues/130). Try a pull request, leave a review, or add your thoughts at [github.com/kubuntu-team/kubuntu.org](https://github.com/kubuntu-team/kubuntu.org).

New: the [Buy page](/buy/) lists products from companies that support Kubuntu, including Kubuntu Focus systems and Klara, an AI assistant for the Plasma desktop ([meetklara.ai](https://meetklara.ai); sold by Timmisun Limited, which has pledged 25% of every sale to Kubuntu). You can also [donate](/donate/).

## Plasma tips

**Add a Virtual Desktop.** Press **Meta+W** to open Overview. Along the top is the desktop bar: click the **+** (Add Virtual Desktop) for a fresh, empty desktop. You can also manage them in System Settings → Virtual Desktops.

{{< figure src="/images/news/kubuntu-monthly-december-2026-tip04-overview-add.png" title="Overview (Meta+W): click + to add a desktop" >}}

{{< figure src="/images/news/kubuntu-monthly-december-2026-tip04-after.png" title="Now two desktops" >}}

**Send a window to another desktop.** **Meta+Ctrl+Left/Right** flips desktops. Add **Shift** and the window comes with you: **Meta+Ctrl+Shift+Right** sends it one desktop to the right, Left brings it back.

{{< figure src="/images/news/kubuntu-monthly-december-2026-tip03-before.png" title="Window on the first desktop" >}}

{{< figure src="/images/news/kubuntu-monthly-december-2026-tip03-after.png" title="After Meta+Ctrl+Shift+Right" >}}

## Discover Hot Pick: Filelight

{{< figure src="/images/news/kubuntu-monthly-december-2026-filelight.png" title="Filelight showing /usr" >}}

Filelight draws your storage as rings so the big stuff jumps out: click to drill in, delete what you don't need. Handy before a fresh install. It is in Discover with about four stars from 76 reviews. More at [apps.kde.org/filelight](https://apps.kde.org/filelight/).

## From the comments

Thanks to @renolisa7059, who came over from Windows and now works and plays games on Kubuntu 26.04 ("simple, fast and friendly"), and to @gibsonswe for the upgrade-watching one-liner. Better Unreal Engine and Blender support: noted.

## Sources

- [KubuQA](https://github.com/kubuntu-team/KubuQA)
- [Launchpad: plasma-workspace](https://launchpad.net/ubuntu/+source/plasma-workspace)
- [Plasma 6.8.3](https://kde.org/announcements/plasma/6/6.8.3/) · [Plasma 6.8.4](https://kde.org/announcements/plasma/6/6.8.4/)
- [KDE Gear 26.08.3](https://kde.org/announcements/gear/26.08.3/) · [Frameworks 6.32.0](https://kde.org/announcements/frameworks/6/6.32.0/)
- [Gear 26.12 schedule](https://community.kde.org/Schedules/KDE_Gear_26.12_Schedule) · [Plasma 6 schedule](https://community.kde.org/Schedules/Plasma_6)
- [Ubuntu 27.04 schedule](https://documentation.ubuntu.com/release-notes/27.04/schedule/)
- [Ubuntu upgrade feed](https://changelogs.ubuntu.com/meta-release)
- [kubuntu.org on GitHub](https://github.com/kubuntu-team/kubuntu.org)
