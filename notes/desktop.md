[WallForge](../README.md) / Windows

# What happens when I click Apply?

The first thing I expect from a wallpaper app is pretty simple. If I try a new wallpaper and it fails to load, I still want my old one there.

For WallForge, a change can involve loading media, opening a WebView2 surface, drawing a scene and attaching a window behind the desktop icons. Any of those steps can fail. The order matters.

![The manager interface and command client send requests to the Windows manager. Core handles rules and storage. The desktop host manages individual players.](../media/windows-architecture.png)

## Two ways to control the same app

I can use the manager or send a command from a shortcut. Either way, I want the running app to own the change. If two separate programs edit the same settings file, each can overwrite what the other just did.

The manager is a C# application built with WPF. A WebView2 interface sends messages to the native host. The command-line client reaches the running manager through a Windows named pipe restricted to the current user. The channel name also accounts for the Windows session and data directory, so an isolated test instance has a separate channel.

Before reading a request body, the listener checks the declared length against a 32 KiB limit. It parses the request and prepares an action. A dry run returns the plan without applying it. For a real change, the manager coordinates the operation with the rest of the app and refreshes the playback state.

## Changing two displays

Here’s the case I find most useful to think through. I already have wallpapers running on two monitors. I pick a new scene for both. The first monitor is ready, but the second renderer stops responding.

1. WallForge checks that the source exists and figures out which displays I selected.
2. It prepares each new wallpaper window while keeping the previous windows alive.
3. If the second renderer fails during preparation, WallForge closes both new windows. The previous assignments stay in place.
4. If both succeed, it finishes the transition, retires the old windows and updates audio routing.

Keeping the old windows around costs memory during a switch. I’m comfortable with that tradeoff because it gives the app a way back if a scene fails. One new window can still become visible before the other, so the monitors might switch a few frames apart.

### When is a wallpaper actually ready?

WebView2 can finish loading a document before the scene has drawn its first frame. There’s another catch. A hidden window waiting for a browser animation callback can stall while the app waits for that window to be ready.

WallForge draws the first frame during setup and waits for the graphics work to finish before it signals that the scene is ready. The host gives the renderer up to 20 seconds to respond. That initial graphics wait happens once when the scene starts.

### Getting behind the desktop icons

WallForge has to find the right parent window in the Explorer desktop hierarchy. The Win32 host handles the classic WorkerW layout and the raised desktop layout used on some Windows 11 systems. When it can’t resolve a usable parent, it reports a failure. Opening an ordinary window over the desktop would put the wallpaper in the way of the icons.

### What if Windows changes underneath it?

Explorer can restart, a display can disconnect or the renderer can stop responding. WallForge checks whether its windows are still attached to the desktop and whether the renderer is healthy. Repeated failures have a retry limit so one bad scene can’t keep restarting indefinitely. I can retry it manually after fixing the problem.

## How the pieces fit together

| Part | What it handles |
| --- | --- |
| Windows app | The WPF manager, library, editor, preview and tray controls. I can try a wallpaper here before applying it. |
| Core | Scene data, package validation, settings and recovery. These rules can be tested without opening a window. |
| Desktop host | Monitor discovery, Win32 window attachment and playback. It tracks each display separately. |
| Scene renderer | Drawing, timing and interaction. The editor and desktop use the same bundled renderer. |
| Command interface | Local automation and status checks. Commands go through the manager so callers can leave the live settings files alone. |

## The import boundary

If I download a wallpaper, I’m giving it permission to change what my desktop looks like. I don’t want to give the person who made it permission to run scripts on my PC.

A scene package describes its layers, media, keyframes and controls. WallForge supplies the effects it knows how to run. That means a brand-new effect may require an update to the app.

- **Opening a package.** The importer checks the manifest, file types, paths and size limits. It rejects duplicate names that differ only by capitalization, since Windows can treat them as the same file.
- **Unpacking it.** Files have to stay inside the package folder. The importer keeps the same archive open under a read lock from validation through extraction.
- **Playing it.** The host maps the allowed local resources, disables browser access to host objects and blocks permission requests, new windows and downloads.

Those checks have limits. WallForge still depends on WebView2, graphics drivers and media decoders. The package rules don’t provide an operating-system sandbox.

## What I can recover

WallForge writes settings to a temporary file and keeps the previous version. If the current JSON is damaged, the app can preserve that copy and load a valid backup. There’s a practical limit here too. Restoring a library entry won’t bring back a deleted video, so I still need a backup of the original media.

[Two independent players in practice](playback.md) · [What I still want to test on hardware](verification.md) · [How the animation works](motion.md)
