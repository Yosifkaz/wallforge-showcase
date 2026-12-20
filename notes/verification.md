[WallForge](../README.md) / Testing

# What passed and what I still want to check

**WallForge 3.61 · Windows · December 20, 2026**

My first question was whether one broken wallpaper could disrupt the rest of the desktop. The display checks covered that case with two players and an isolated library. I’ve separated the app checks from the animation measurements below.

| Area | Result | What the checks cover |
| --- | --- | --- |
| .NET core | 204 checks passed | Package imports, damaged settings, backups, display selection, scheduling and editor data |
| JavaScript | 20 test suites passed | Animation timing, layer links, reactions, camera motion and rendering behavior |
| Display management | 28 checks passed | Independent queues, shuffle prediction, mute, pause, disconnects, reconnects, invalid files and retries |
| Daylight scheduling | 18 checks passed | Unsaved drafts, persistence, different plans per screen, theme changes and catching up after a pause |
| Street preview | Timed out on the first run and passed on an isolated rerun | Selecting scenes, jumping to cues, stepping through frames, pausing, interacting and reopening an exported package |
| Animation | 32,400 poses matched when revisited | Two cities, nine screen shapes and a different playback order |

## How I checked display behavior

The app ran with two offscreen players and separate test data. The checks drove the UI and inspected playback state, including which player stayed alive after a simulated disconnect. They also saved settings and loaded them back. This covers the app’s decisions under repeatable conditions. It leaves real cable disconnects, graphics driver behavior and physical monitor scaling to a separate hardware test.

[Read the test sequence and see the Displays and Daylight screens.](playback.md)

## The preview timeout

The first run stopped in Baghdad, one step after **Release**. That shortcut goes to 26.48 seconds. Pressing the forward arrow should add 1/30 of a second, but the test timed out waiting for the preview to report that value.

The next run finished in both Baghdad and Basra. It also stepped backward from zero to the end of the loop and forward again.

I don’t know yet whether the renderer showed the wrong frame or the test missed the update. I’d compare three timestamps on a fresh launch and again after the scene has loaded once.

1. The time the control requested.
2. The time the renderer reported back.
3. The time the preview panel displayed.

That would help narrow down where the two runs differed.

## How the animation checks work

The 30-second story was sampled 60 times per second. That gives 1,800 moments per layout. With two cities and nine layouts, that comes to **32,400 poses**.

The width-to-height ratios were 0.45, 9∶16, 0.75, 0.82, 1∶1, 4∶3, 16∶9, 21∶9 and 32∶9.

| Question | How it was checked | Result |
| --- | --- | --- |
| Does jumping around change a pose? | Visit every timestamp in a different order and compare the rail, lantern, wrists, feet and body positions. | All 32,400 comparisons matched exactly. |
| Does a closed hand stay on the rail? | Account for the character’s lean and movement, then measure the distance from each wrist target to its handle. | 13,968 comparisons. Every difference was below 0.000001 scene units. |
| Do planted shoes slide? | Compare horizontal positions on consecutive samples when the same foot is flat on the ground both times. | 110,314 comparisons. Every difference was below 0.000001 scene units. |

<details>
<summary><strong>Where the grip and foot counts come from</strong></summary>

The grip check covers samples 369–474 and 1430–1517, including both endpoints and counting from zero. That’s 194 moments with four hands, two cities and nine layouts. The check also requires all four hands to be fully closed throughout those intervals.

For the shoe check, a foot counted as planted when its lift was below 0.00000001 scene units in both samples. The number of qualifying pairs changes with the layout and the movement.

The distances use the scene’s coordinate system. A tiny difference here tells me the math is consistent. A sleeve can still cover the wrong part of a hand, which is why I also look at the [actual frames](motion.md).

</details>

## What I’d test next

- **Two physical monitors.** The UI test uses two surfaces on one machine. I’d like to unplug one monitor during a wallpaper change, check the picture and audio on the other, then reconnect at a different display scale.
- **Long sessions.** I want to track frame pacing, memory, GPU use and battery drain over several hours. Checking 60 poses per second doesn’t tell me how many frames a PC can draw consistently.
- **Small visual details.** I’d compare the same frames after each animation change, especially the sleeve edges, the kitten’s paw touching the palm and the instant the story loops.

## Which versions are shown here?

The Displays, Daylight and Library screenshots come from isolated runs of 3.61. The architecture diagram summarizes the Windows app. The eight-second animation preview combines two scenes from 3.58. The lantern frames and grip measurements come from 3.61. The Layer Studio screenshot is from 3.39 and the Scene choices panel is from 3.34. The preview uses a lower resolution and frame rate for GitHub.

[Back to WallForge](../README.md) · [How the Windows app works](desktop.md)
