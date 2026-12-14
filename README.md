# Tweakora

Tweakora is a free Windows 10 and 11 app that puts the settings people usually hunt for in forum posts, registry guides and five different utilities into one place. You can make Windows faster, quieter and more private, keep an eye on your hardware, control your RGB lighting and get your games running smoothly. Every change it makes can be undone.

There's no account, no subscription, no ads and no telemetry.

This repository holds the downloads and release notes. The app checks this page for updates.

> Tweakora is still a pre-release (version 0.x). It has a solid safety net, but keep the restore points on and read [If something goes wrong](#if-something-goes-wrong) before you start.

## Download

Go to [Releases](../../releases) and pick one of these files from the newest version:

| File | What it is |
|---|---|
| `TweakoraSetup-x.y.z.exe` | The installer. Most people should use this one. It installs to Program Files, adds a Start menu entry and can update itself later. |
| `Tweakora.exe` | The portable version. One file, nothing to install. Put a file called `portable.txt` next to it and Tweakora keeps all its data in that folder, which is handy on a USB stick. |
| `SHA256SUMS.txt` | Checksums for both files, so you can check that your download wasn't changed. The built-in updater checks them for you. |

You need Windows 10 or 11 (64-bit) and an administrator account. Everything else is included: the app bundles its own .NET runtime, which is why the file is about 70 MB.

### Why Windows warns you about Tweakora

When you start the installer, Windows may show a blue screen saying "Windows protected your PC", or your browser may say the file "isn't commonly downloaded". This doesn't mean a virus was found. It means Windows doesn't know who made the file yet.

Windows decides how much to trust a download in two ways:

1. **A code-signing certificate.** Developers can buy a certificate that proves who they are, and use it to sign their files. Windows then shows the developer's name instead of "Unknown publisher". These certificates cost money every year, and getting one means going through an identity check, which is aimed at companies.
2. **Reputation.** Microsoft SmartScreen keeps track of how many people download and run a file without problems. Files that lots of people use stop triggering the warning after a while.

Tweakora is a free app made by one person in their spare time. It isn't signed because there's no budget for a yearly certificate, and it's new, so it hasn't built up a reputation yet. Every new version starts from zero again. Big apps don't get this warning because their makers pay for signing, not because they're safer.

To start Tweakora anyway, click **More info**, then **Run anyway**. Windows asks for administrator rights next, because Tweakora changes system settings.

If you'd like to check the file before you run it, you have a few options:

- Compare its checksum with `SHA256SUMS.txt` from the same release. If they match, the file is exactly the one that was published here.

  ```powershell
  Get-FileHash .\TweakoraSetup-x.y.z.exe
  ```

- Upload it to [VirusTotal](https://www.virustotal.com), which scans it with about 70 antivirus engines. An unsigned app that changes Windows settings can get one or two "generic" or "suspicious" flags from smaller engines. That's a common false positive for tweaking tools. Several big-name engines flagging it would be a reason to stop.
- Windows Defender scans the file anyway when you download and run it.

Signing will be added if the project ever gets the means for it. Until then, the checksums are how you can tell that a file really came from this page.

## What Tweakora can do

### Tweaks

About 500 Windows settings, sorted into more than 20 categories: performance, power and CPU, graphics, gaming, network, memory and storage, privacy, telemetry, Copilot and AI features, security, Windows Update, browsers, services, scheduled tasks, Explorer, the taskbar and Start menu, right-click menus, appearance and input.

Each tweak tells you in plain words what it changes and what you'll notice. Each one also has a risk level. Safe tweaks have no real downside. Moderate ones have a trade-off, which the tweak spells out. Advanced ones are for people who know what they're doing, and they stay hidden until you switch to a higher user level.

Tweaks that only change how Windows looks are kept apart from the rest, so applying a performance preset never rearranges your taskbar.

If you'd rather not pick tweaks one by one, **Auto Optimize** looks at your PC first. It checks whether it's a laptop or desktop, which graphics card you have, and whether you have an SSD or a hard drive. Then it suggests a profile (Balanced, Gaming, Privacy, Minimal or Laptop). You see the full list and can untick anything before it runs, and you can undo the whole run afterwards.

### Undo and backups

Before Tweakora changes a setting, it saves the old value. That's how every tweak can be reverted exactly, even weeks later and after restarts. Before bigger batches it also makes a Windows restore point.

The **Backups & Undo** page lists everything Tweakora changed. You can undo one tweak, a whole session, or everything at once with **Undo all Tweakora changes**. You can also save your setup to a file and load it on another PC.

### Games

**Game Mode** notices when a game starts and applies the boosts you picked for it: higher priority, a faster power plan, pausing background services and so on. When you close the game, everything goes back. You can set up a different profile per game.

The **FPS overlay** shows frame rate and frame times in a corner of the screen while you play.

**Game network** checks the ping to game servers, tests how much your connection lags under load (bufferbloat), and can tag game traffic so routers that support it give it priority.

### Performance modes

Five modes you can switch between with one click or a hotkey:

| Mode | What it does |
|---|---|
| Eco | Saves power and keeps things cool. |
| Silent | Turns off CPU turbo and sets quiet fan curves, for as little fan noise as possible. A bit slower, much cooler. |
| Balanced | Normal Windows behaviour. |
| Performance | A faster power plan and fewer power-saving tricks. |
| Ultimate | Everything at full power, fans included. |

A mode only undoes what it changed itself, so switching back and forth never messes up your other tweaks.

### Process rules

Give a specific app a fixed CPU priority, keep it on certain CPU cores, or put it in efficiency mode, and Tweakora applies the rule every time that app starts. On processors with two core groups, like the Ryzen 9 7900X or 9900X, you can keep a game on one group. There's also an optional balancer that briefly turns down background apps that hog the CPU while you play. System processes are never touched, and every change lasts only while the app runs.

### Hardware monitor

Live temperatures, clock speeds, usage and fan speeds for your CPU, graphics card, memory, drives and network, with graphs. It also checks your drives' health and warns you when something looks wrong, like a drive that's reporting errors or a CPU that's running too hot. Fan curves let you control fans where your hardware allows it.

### RGB Studio

One place for all your lighting, whatever brand it is. Tweakora talks to [OpenRGB](https://openrgb.org), which supports most motherboards, graphics cards, RAM, LED strips, keyboards and mice, as well as Windows Dynamic Lighting. On your home network it can also drive WLED strips, Philips Hue lamps and Nanoleaf panels.

There are more than 50 effects and 45 ready-made profiles. Some react to your music, some to what's on your screen, some to your CPU temperature, and some light up the keys you type. You can stack effects in layers, place your devices on a canvas so effects flow across your whole setup, or set one color per zone like in MSI Mystic Light.

Storage drives with RGB only ever get a calm static color, to avoid sending them constant updates.

### Tools

Tweakora also replaces a handful of separate utilities:

- a task manager, a startup manager and a disk analyzer that shows what's filling your drives
- cleanup for temporary files, and a debloat page for removing apps Windows installs by default
- an uninstaller that also finds leftovers, and an app installer that uses winget
- update checks for your apps and drivers
- network tools for DNS, the hosts file and speed tests
- a security check, a privacy monitor that shows which apps used your camera, microphone or location, and a diagnostics page for crashes and blue screens
- repair tools (SFC, DISM, network reset)
- a benchmark with history, device tests for your keyboard, mouse, controller, screen, speakers, mic and camera, and display profiles
- automations, such as switching to Silent mode at night
- for experts, a Windows ISO builder and a GPU tuning lab

### Made for beginners too

The first time you open a tool, a short tutorial explains what it's for and walks you through the important buttons. You can skip it, bring it back with the **?** button in the title bar, or switch tutorials off in Settings.

There are three user levels. Simple shows only the safe options, Advanced shows more, and Expert shows everything behind clear warnings.

Tweakora comes in 13 languages: English, Dutch, German, French, Spanish, Portuguese, Italian, Polish, Turkish, Russian, Chinese (Simplified), Japanese and Korean. It follows your Windows language unless you pick another one in Settings.

You can choose a dark, light or OLED black theme with your own accent color.

## Safety

These are the rules every tweak in Tweakora has to follow:

1. It has to be a real, documented Windows setting. That means Microsoft documentation, Group Policy, or a setting that well-known tools have used for years. Tweakora doesn't ship placebo tricks like "RAM cleaners".
2. It has to be reversible. The original value is stored before anything changes.
3. Its risk is stated honestly, and risky tweaks are never part of automatic profiles.
4. Tweakora never reads Windows output that changes with your language, so it behaves the same on every language.

Every optional feature, such as RGB, the overlay, fan control or automations, can be switched off in Settings. Once it's off, nothing of it runs in the background.

## If something goes wrong

Open **Backups & Undo** and press **Undo all Tweakora changes**. You can also find it with Ctrl+K or in the tray menu. It makes a restore point first. Then it turns off performance modes, hands the fans back to the BIOS, puts the graphics card back to stock, stops RGB and Game Mode, and reverts every tweak. Afterwards it shows you what worked.

If Tweakora itself won't start properly, hold **Shift** while it starts, or run `Tweakora.exe --safe`. That opens it with nothing running in the background. Tweakora also does this on its own if your PC crashed twice in a row while it was running.

If Windows won't start normally, boot into Safe Mode, open a Command Prompt as administrator, go to the Tweakora folder and run:

```
Tweakora.exe --undo-all --silent
```

## Updating

Tweakora checks this page for new versions when it starts. You can turn that off in Settings or check by hand with **Settings → Check now**. When there's a new version it asks first, downloads it, checks the checksum and installs it. Nothing is downloaded without your OK.

If you're on version 0.9.0 or older, the update check can't see this page yet. Install the newest `TweakoraSetup` by hand once, and updates work from inside the app after that.

## Privacy

Tweakora has no account, no telemetry, no analytics and no automatic crash upload. Settings, backups and logs stay on your PC in `C:\ProgramData\Tweakora`. Crash reports are saved locally, and you decide whether to share them. Before you do, a filter removes your user name, PC name and folder paths.

The app only goes online for the update check, or when you press a button that needs the internet, such as installing an app, running a speed test or checking a file on VirusTotal. Network lights and OpenRGB only talk to devices on your own network or your own PC.

## Questions

**Is it really free?**
Yes. No paid version, no features behind a paywall, no account.

**Will it break my PC?**
Every tweak can be undone, and the risky ones are labelled and hidden by default. It's still a young app, so keep the restore points on and start with Auto Optimize or the Safe tweaks.

**Is the SmartScreen warning a sign that something's wrong?**
No. It shows up for every app that isn't code-signed and isn't widely downloaded yet. See [Why Windows warns you about Tweakora](#why-windows-warns-you-about-tweakora).

**Why does it need administrator rights?**
Most Windows settings it changes, like services, power plans and system policies, can only be changed by an administrator.

**Why is the file so big?**
It includes the .NET runtime, so you don't have to install anything else.

**Where is the source code?**
The source code isn't public yet. This repository only has the downloads.

**I found a bug, a translation mistake or have an idea.**
Open the **Feedback** page in Tweakora (under Help in the sidebar). It fills in your version and Windows build, and opens a ready-made email or GitHub report. You can also open an [issue](../../issues/new/choose) here directly, or email missbubblesstudio@gmail.com. Tweakora can make a support bundle (Settings → Create support bundle) that you can attach. It has the privacy filter applied.
