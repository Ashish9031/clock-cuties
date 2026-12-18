![Clock Cuties](images/banner.png)

# Clock Cuties 🐻

**Stop checking the clock. Start focusing.**

Clock Cuties is a small, free app for **Windows** and **Mac**. When you start a focus session, it covers your computer's clock with a row of cute characters. They bounce, blink and change every 25 seconds. When your time is up, a chime plays, happy stars appear, and the characters slide away so you can see the clock again.

## ⬇️ Download

| Your computer | Download |
|---|---|
| **Windows** 10 or 11 | [ClockCutiesWindows.zip](downloads/ClockCutiesWindows.zip) |
| **Mac** (macOS 11 or newer) | [ClockCutiesMac.zip](downloads/ClockCutiesMac.zip) |

Click the link for your computer, then click the **Download raw file** button (the small download arrow on the right side of the page that opens).

## What it looks like

During a focus session, the cuties sit on top of the clock:

![Clock Cuties covering the Windows clock](images/windows-focus.png)

When time is up, the stars celebrate and your clock comes back:

![Focus done](images/times-up.png)

On a Mac, the cuties cover the clock in the menu bar at the top of the screen:

![Clock Cuties on Mac](images/mac-focus.png)

There are 13 original characters, including animals and little kids:

![The characters](images/characters.png)

## Features

- Focus timer: 15, 25, 45, 60 or 90 minutes
- A cover you can drag over your clock and resize; it remembers where you put it
- New cuties every 25 seconds, or click them to shuffle
- A chime and a little celebration when your session ends
- Nothing to buy, no account, no internet needed

## How to install on Windows

1. Download **ClockCutiesWindows.zip**.
2. Right-click the zip file and choose **Extract All**, then click **Extract**.
3. In the folder that opens, double-click **Start Clock Cuties.bat**.
4. If a blue box says "Windows protected your PC", click the small **More info** link, then click **Run anyway**. This is normal for small apps that aren't from a big company. The first start takes a few seconds.
5. A little bear appears in the bottom right corner, near the Wi-Fi and sound icons. If you can't see it, click the small **^** arrow next to those icons.

**To use it:** right-click the bear and choose **Show cover now**. Drag the cuties over your clock (use **Size** in the same menu if they don't fit), then click **Show cover now** again to hide them. Now right-click the bear, choose **Start focus**, and pick your minutes. Tip: double-click the bear for a quick 25 minutes.

**Start it automatically when your PC turns on (optional):** press **Windows key + R**, type `shell:startup`, press **Enter**, and put a shortcut to **Start Clock Cuties.bat** in the folder that opens.

> On a work computer, check with your IT team first. Some workplaces block apps like this.

## How to install on Mac

1. Download **ClockCutiesMac.zip** and double-click it in your Downloads folder to unzip it.
2. Open Terminal: press **Command + Space**, type **Terminal**, and press **Return**.
3. Paste this line and press **Return**:
   ```
   bash ~/Downloads/ClockCutiesMac/make-mac-app.sh
   ```
4. The first time, a pop-up may ask to install Apple's free **Command Line Tools**. Click **Install**, then **Agree**, wait for it to finish, and run the same line again.
5. When it says **Done!**, a little bear appears in the menu bar at the top right of your screen. Click it for the same menu as on Windows.

The app is saved as **Clock Cuties** in the Applications folder inside your home folder. To open it at login: click the **Apple menu** at the top left, go to **System Settings**, then **General**, then **Login Items**. Click the **+** under "Open at Login" and choose Clock Cuties.

## How it is built

- **Windows:** one PowerShell file with the app written in C# inside it, using the drawing tools built into Windows. Nothing extra to install.
- **Mac:** one Swift file, built into a real Mac app by `make-mac-app.sh`.
- **Characters:** every character is drawn from simple shapes in code, so they stay sharp at any size.

I built Clock Cuties with Claude as my AI coding partner: I came up with the idea and decided how it should work, and we built it together.

## Feedback

This is a new project. If something doesn't work on your computer, please open an **Issue** on this page and tell me what happened.

## License

Free to use and share under the MIT License. See [LICENSE](LICENSE).
