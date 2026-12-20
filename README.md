# WallForge · Windows desktop application

WallForge is my Windows app for managing wallpapers across multiple monitors, scheduling changes and building interactive scenes in a visual editor.

I wanted to be able to pause one screen, let the other keep playing and change either one without restarting the whole desktop. That sounds simple until a monitor disconnects halfway through a switch or the next file in a playlist is missing.

**C# · .NET 10 · WPF · Win32 · WebView2 · JavaScript · WebGL · FFmpeg**

[Windows architecture](notes/desktop.md) · [Playback and scheduling](notes/playback.md) · [Testing and results](notes/verification.md) · [Animation example](notes/motion.md)

![WallForge Displays screen with landscape and portrait monitors, independent audio controls and a five-item playback queue.](media/displays.jpg)

*WallForge 3.61 running with two simulated displays. The landscape display has a five-item queue. The portrait display is muted.*

## What I wanted the app to handle

| What I do | What WallForge does |
| --- | --- |
| Pause one monitor | Holds that player and its countdown while the other monitor continues. |
| Unplug a monitor | Keeps the remaining player running and saves the disconnected display’s plan for when it comes back. |
| Pick a file that won’t load | Keeps the current wallpaper available. During rotation, it looks for another usable item in the queue. |
| Change a schedule | Lets me preview the day on both screens before saving my changes. |
| Control the app from a shortcut | Sends the request to the running Windows app through a local command interface. |

## How the Windows app works

The part I care about most is what happens **between clicking Apply and seeing the new wallpaper**. The current wallpaper stays alive while WallForge prepares the replacement. If the new scene fails to draw its first frame, the app still has a working player to fall back on.

![WallForge application architecture. The manager interface and local command client connect to the Windows manager, which uses core rules and coordinates a desktop host with a player for each display.](media/windows-architecture.png)

The WPF manager handles commands and settings. The desktop host uses Win32 to place wallpaper windows behind the icons. WebView2 runs the interface and the interactive scenes in separate browser contexts.

[Read how the app handles window attachment, failed switches, local commands and recovery.](notes/desktop.md)

## Scheduling two monitors

![The Daylight editor previews dusk on two displays. The timeline is set to 18:20 while live playback is still in the day period.](media/daylight.jpg)

Look at **18:20** in the preview and **Live now · Day** underneath it. I can drag the timeline into the evening, see what each monitor will show and leave the actual desktop alone. I can also have one monitor follow the clock while the other follows the Windows theme.

[See the two-display test, including pause, reconnect and a broken queue.](notes/playback.md)

## Building the editor

![Layer Studio shows a layer list, a live composition, a reaction inspector and a keyframe timeline.](media/studio.jpg)

I wanted to change the behavior of a wallpaper without rebuilding the app. In **Layer Studio**, I can arrange layers, edit keyframes, link movement and decide what happens when someone clicks an object.

In this example, clicking the center sends a reaction around eight targets. The numbers show how long each target waits. A fresh press restarts the group so clicks don’t leave an ever-growing list of pending events. One test sends **1,000 presses** and checks that hiding the source cancels the remaining reactions.

<details>
<summary><strong>How five layers become one user setting</strong></summary>

![Scene choices editor with separate columns for Stars, Lanterns, Both and Clear.](media/choices.jpg)

The stars in this scene use four layers and the lanterns use one. I can group those layers under **Sky lights**, assign them to options and choose the default. Someone using the wallpaper only has to choose **Stars**, **Lanterns**, **Both** or **Clear**. Saving the group creates one undo step.

</details>

## How I checked it

The 3.61 review passed **204 core checks**, **20 JavaScript suites**, **28 display checks** and **18 Daylight checks**. The display tests used two simulated monitors. One separate preview check timed out on the first run and passed on a rerun.

[What the tests covered and what I still want to check on physical hardware](notes/verification.md)

## One example of what runs inside WallForge

For Ramadan, I wanted an Iraqi street where people work together to hang decorations. Getting the hands and footsteps right gave me a reason to look closely at the editor’s timeline and the renderer’s behavior when jumping between frames.

[Watch the Baghdad and Basra demo and see how the character animation works.](notes/motion.md)

---

**[Yosifkaz](https://github.com/Yosifkaz) · WallForge 3.61**

I’m sharing the design, screenshots and test results here. The application, project files and source code stay private.
