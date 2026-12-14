# Pi R Setup Assist

**Get your computer ready for a Pi R Academy course in one go.**
Pick your course, and the app checks your computer, installs every tool the course needs,
fixes common install problems on its own, and tells you when you're ready for class.

<p align="center">
  <img src="media/intro.gif" alt="Pi R Setup Assist opening screen" width="640">
</p>

<p align="center">
  <a href="../../releases/latest/download/PiRSetupAssist-macOS.zip"><b>Download for macOS</b></a>
  &nbsp;·&nbsp;
  <a href="../../releases/latest/download/PiRSetupAssist-Windows.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="media/tour.mp4">Watch the 30-second tour</a>
</p>

## Download

Always use the links below. They point at the newest release, so they never change.

| Platform | Download | Notes |
|---|---|---|
| **macOS** 14 or later | [PiRSetupAssist-macOS.zip](../../releases/latest/download/PiRSetupAssist-macOS.zip) | Signed and notarized by Apple |
| **Windows** 10 or later | [PiRSetupAssist-Windows.exe](../../releases/latest/download/PiRSetupAssist-Windows.exe) | **Recommended.** Just download and run |
| Windows (alternative) | [PiRSetupAssist-Windows.zip](../../releases/latest/download/PiRSetupAssist-Windows.zip) | For machines where policy blocks `.exe` files |

See [what's new in the latest version](../../releases/latest).
You can also browse every version on the [Releases](../../releases) page,
where each version shows its own download count.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Pi-R-SQUARE-Co-ltd/PiRSetupAssist-releases/main/badges/all-dark.svg?d=3">
  <img src="https://raw.githubusercontent.com/Pi-R-SQUARE-Co-ltd/PiRSetupAssist-releases/main/badges/all-light.svg?d=3" alt="Download counts">
</picture>

These counts come from GitHub and are refreshed automatically.

## How it works

Three steps, and the app walks you through each one. The scene on the left follows along as you go.

<p align="center">
  <img src="media/walkthrough.gif" alt="Walking through the device check, tools, install, GitHub and ready screens" width="640">
</p>

| | |
|---|---|
| <img src="media/courses.jpg" alt="Choose your course"> | <img src="media/device.jpg" alt="Device check"> |
| **Choose your course.** Each course needs different tools and a different computer, so the app checks for the one you pick | **Spec Scan.** Checks macOS or Windows version, memory, free space, chip, admin rights and your internet connection against the course requirements |
| <img src="media/tools.jpg" alt="Tools on this computer"> | <img src="media/install.jpg" alt="Installing"> |
| **See what's missing.** Shows which tools are already there and installs only what isn't | **Instant Setup.** One button installs and updates everything. You can pause or cancel at any time |
| <img src="media/smartfix.jpg" alt="Smart Fix"> | <img src="media/github.jpg" alt="Connect GitHub"> |
| **Smart Fix.** When a step fails, the app tries known fixes one by one and carries on once one works. If none do, it sends the team a short report with a problem code | **Connect GitHub.** One button copies your code and opens GitHub, then the app finishes the connection for you (Claude Code course) |
| <img src="media/ready.jpg" alt="Ready for class"> | <img src="media/help.jpg" alt="Ask Helper"> |
| **Ready for class.** Every tool with its version, and a reminder of anything left to do | **Ask Helper.** Tap **?** for answers about your own computer, such as which courses it can take or why a check failed |

**Light and dark mode.** The app follows your system, or you can choose in About.

| | |
|---|---|
| <img src="media/install-dark.jpg" alt="Installing in dark mode"> | <img src="media/ready-dark.jpg" alt="Ready screen in dark mode"> |

### On Windows

Same steps and same look on Windows. The device check also looks at Windows Update.

| | |
|---|---|
| <img src="media/win-intro.jpg" alt="Windows: Welcome" width="480"> | <img src="media/win-courses.jpg" alt="Windows: Choose your course" width="480"> |
| Welcome | Choose your course |
| <img src="media/win-device.jpg" alt="Windows: Spec Scan (adds Windows Update and winget)" width="480"> | <img src="media/win-tools.jpg" alt="Windows: Tools on this computer" width="480"> |
| Spec Scan (adds Windows Update and winget) | Tools on this computer |
| <img src="media/win-install.jpg" alt="Windows: Instant Setup" width="480"> | <img src="media/win-smartfix.jpg" alt="Windows: Smart Fix (here turning on Virtual Machine Platform for Claude Cowork)" width="480"> |
| Instant Setup | Smart Fix (here turning on Virtual Machine Platform for Claude Cowork) |
| <img src="media/win-github.jpg" alt="Windows: Connect GitHub" width="480"> | <img src="media/win-ready.jpg" alt="Windows: Ready for class" width="480"> |
| Connect GitHub | Ready for class |
| <img src="media/win-install-dark.jpg" alt="Windows: Dark mode" width="480"> | <img src="media/win-ready-dark.jpg" alt="Windows: Dark mode" width="480"> |
| Dark mode | Dark mode |
| <img src="media/win-help.jpg" alt="Windows: Ask Helper" width="480"> |  |
| Ask Helper |  |


## Which course, and what your computer needs

The app supports three courses and checks the right requirements for whichever one you pick.
The courses do not ask for the same things, so a computer can be fine for one and not another.

| Course | What it needs |
|---|---|
| **Claude Code** · Vibe Coding for Business | 8 GB RAM, 10 GB free. Windows 10 version 1809 or later, or macOS 14 or later |
| **Claude Cowork** · Agentic AI for Smart Working | 8 GB RAM (16 GB recommended), 20 GB free (25 GB recommended). **Windows 10 version 2004 or later**, higher than the other course, or macOS 14 or later. On Windows the app switches on one system feature for you and asks you to restart once |
| **Advanced Claude Cowork** · Mastering Skill & Agent System | Same as Claude Cowork, but more free space: 25 GB (30 GB recommended). Also installs Git, Node.js and Obsidian |

All courses need a Claude plan of Pro or above. The app cannot check that for you.

**Two things worth knowing before you start either Cowork course**

- **Windows on ARM** is officially supported, but a lot of people have reported that the course
  workspace does not open at all on those machines, and there is no fix yet. If you have a
  choice of computer, use an Intel or AMD one. The app will tell you if yours is affected.
- **The workspace grows.** It starts small and can reach around 10 GB over time, and nothing
  reclaims that space automatically. The app re-checks your free space each time you open it.

## How to install

**macOS** Unzip the file and drag `PiRSetupAssist.app` into your Applications folder, then open it.

**Windows** Download the `.exe` and double click it. Nothing to unzip, and nothing needs to be
installed first: .NET and the Windows App Runtime are bundled inside.
Windows may show a SmartScreen warning the first time because the file came from the internet.
Choose **More info**, then **Run anyway**.

If you use the `.zip` instead, extract **all** of it first, then run `Pi R Setup Assist` from the
extracted folder. Running it directly from inside the zip will fail.

**Updates are automatic.** Once installed, the app updates itself when you close it.
If a new version won't start, it goes back to the previous one. There's no need to download again.

## Ratings and anonymous data

The last screen asks you to rate the setup from one to five stars.

Ratings and install step timings are processed anonymously. They help the team see which
steps are slow or confusing. They contain no name, no computer name and none of your files.
You can switch this off at any time under **About** (the Pi R badge) with the
**ข้อมูลการติดตั้ง** switch.

## About the source code

This repository holds installers only. It contains no application source code.
The "Source code (zip / tar.gz)" links that GitHub attaches to every release therefore
contain nothing but this README file and the pictures it uses. GitHub adds those links
automatically to every tag and they cannot be turned off. The application source lives in a
private company repository and is not available for download.

© PI R SQUARE CO., LTD.
