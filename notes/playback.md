[WallForge](../README.md) / Playback and scheduling

# What happens to the other monitor?

The easiest way to explain why I wanted separate players is to hit **Pause**. If I pause the wallpaper on my main screen, I expect the one on the side to keep going. If I pause WallForge from the global controls, I expect both to stop where they are.

The interesting part is the countdown. Freezing the picture while its timer keeps running could make the wallpaper change the second I resume it.

![The Displays panel shows two test monitors, a separate mute button on the portrait screen, and a two-minute timer on the main screen.](../media/displays.jpg)

## Choosing a wallpaper without interrupting playback

![WallForge Library with a preview panel for the selected wallpaper, controls for stepping through a scene and a separate display selector.](../media/library.jpg)

Selecting a card loads the preview. **Apply wallpaper** targets the chosen display or all displays. That separation lets me scrub through a scene and try its controls before replacing the wallpaper that’s already running.

## One queue per display

Each monitor can have its own queue, interval, shuffle order, pause state and mute setting. A queue can also follow a collection. That gives me two different ways to reuse a set of wallpapers.

- **Link a collection** when I want future changes to appear automatically.
- **Load a saved mix** when I want a separate copy that I can rearrange without changing the original.

The **Up next** view shows a prediction using cover images. Opening it shouldn’t start playback or use up a shuffle pick. Another monitor changing first can affect that prediction when **Prefer different wallpapers** is on.

## A test with two players

The 3.61 test ran the Windows app with two offscreen players. One represented a landscape screen and the other a portrait screen. The app had its own test library so the checks could change assignments without taking over the desktop.

| Action | Observed result |
| --- | --- |
| Build and reorder a five-item queue | Nothing started playing until the mix was started. |
| Start the second display from a linked collection | The second player skipped a duplicate because another item was available. |
| Mute the second screen, then pause the first | Only the second screen was muted. Its timer still advanced while the first was paused. |
| Disconnect the second display | The first kept the same renderer. Its queue continued running. |
| Reconnect the second display | The app restored the missing player and its mix. |
| Edit a copy of the saved queue | The copy had four entries while the original queue and saved preset still had five. |

### The test I’d show first

Give a running player three choices for its next wallpaper. The first file is missing. The second exists but contains an unreadable scene. The third is valid.

The current wallpaper stayed up while WallForge narrowed the queue to the usable file. On retry, only the affected monitor switched. When the queue had no usable files at all, that monitor waited 15 seconds before retrying while the other monitor kept rotating.

That last case matters to me. A missing file on one screen shouldn’t interrupt a working setup on another.

## A schedule is different from a countdown

![Daylight editor showing the clock, an evening preview, individual screen plans and four time periods.](../media/daylight.jpg)

An interval tells the player how long to keep the current item. A schedule tells it what belongs on screen **now**. After a long pause those can give very different answers.

The Daylight test moved a simulated clock from 08:00 to 18:00 while playback was paused.

| Point in the test | Landscape | Portrait |
| --- | --- | --- |
| 08:00, running | Koi Garden | Beacon Point |
| 18:00, still paused | Koi Garden | Beacon Point |
| 18:00, resumed | Samurai Sunset | Moonfall |

Both displays caught up to their own plans on resume. A separate check switched one display to follow the Windows theme. Changing the theme left the clock-based display alone.

The tests also covered unsaved drafts. I can copy a plan to another display, adjust its time periods and preview both versions. Enabling one should leave the other draft alone. A shared plan can take over both screens without erasing the individual plans.

## Where I’d take this next

The simulated displays make it easy to repeat the same sequence. The next step is to unplug a real monitor during a transition and reconnect it with different scaling. I’d watch the surviving window, the audio route and whether the returning display picks up the right schedule.

[Windows architecture](desktop.md) · [Test results](verification.md)
