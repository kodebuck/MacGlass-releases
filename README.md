# MacGlass

**A free, macOS-style glass dock and menu bar for Windows 10 and 11.**

MacGlass replaces the Windows taskbar with a glass dock at the bottom and a top bar at the top. It's built from scratch for Windows, and it updates itself.

## ⬇️ Download

**[Download MacGlass-Setup.exe (latest version)](https://github.com/kodebuck/MacGlass-releases/releases/latest/download/MacGlass-Setup.exe)**

Run it and click **Install**. MacGlass starts straight away and from then on starts with Windows.

> **"Windows protected your PC"?** MacGlass is new, so Windows SmartScreen doesn't recognise it yet.
> Click **More info → Run anyway**.

## ✨ What you get

- **Real frosted glass.** The dock, top bar and panels blur whatever is behind them. Several themes, including **Liquid glass**, which bends what is behind it, and **Pure glass**, which is clear glass with no colour of its own.
- **Glass dock.** Icons magnify under the pointer. You can pin your apps, drag to reorder and drop files onto apps. Hold a dragged file over an app's icon and its window comes forward, so you can drop the file anywhere in it; if the app isn't open, it opens. Drop any folder on the dock to keep it as a stack, next to Downloads and the Recycle Bin. Right-click an icon for its menu, with the app's name at the top. Red badges show an app's new notifications.
- **Websites and your old taskbar pins.** Right-click the Apps icon in the dock to add a website, pick one from your bookmarks, or bring over the apps and websites pinned on the Windows taskbar.
- **Windows that fly into the dock.** Minimized windows shrink into their own dock icon and come back from it.
- **Window previews and jump lists.** Hover a running app to see its windows. Right-click it for recent files and tasks.
- **Top bar.** It shows the app you're in plus Wi-Fi, sound, battery, keyboard language, clock and calendar, and all your tray icons. Icons you choose to always show sit right on the bar. A Control Center has quick settings, and its Bluetooth panel shows your devices with their battery and connects headphones and speakers with a click.
- **The notch.** Rest the pointer at the middle of the top edge for what's playing, your clipboard history and the Shelf.
- **Share with your phone.** Send files, photos and text between your PC and an iPhone or Android phone over your own Wi-Fi, with no account or cloud. It isn't encrypted on your network, so avoid it on public Wi-Fi.
- **Mac makeover (optional).** Pointers, sounds, a font, icons and wallpaper for Windows. All off to begin with, and one button puts the originals back.
- **Mac icons for your files (optional).** Zip, text, PDF, Office, picture, music, video, code and other files, as white pages or coloured squares. Turn them on in **Settings > Appearance > Mac file icons**; no permission needed, and Windows' own icons come back when you switch it off.
- **Mac-style notifications.** Banners slide in at the top (you choose where), and a bell on the top bar opens the list. **Win+N** opens it too.
- **Mac-style volume and brightness pop-ups.** The volume keys change the volume in sixteen steps like a Mac.
- **Privacy and system indicators.** The top bar shows when an app uses the microphone, camera or location, and when Windows needs a restart for an update.
- **On-screen keyboard.** It's one click away on the top bar, with Mac keyboard colours.
- **All apps (Launchpad-style).** Every app on the PC, in the same folders as the Start menu or all together, with search. You choose the size of the icons and the space between them.
- **Spotlight-style search.** Press **Alt+Space**. It finds apps, Windows settings and system tools, your recent files and files in your folders, newest first. The Start menu searches the same way.
- **Mac-style app switcher.** **Alt+Tab** shows your open apps as big icons, one per app, like Cmd+Tab.
- **Quick Look.** Select a file or folder in File Explorer and press **Space** to preview it.
- **Everything the taskbar does:**
  - Win+1…9 opens the matching dock app;
  - Win+B opens the tray icons;
  - Win+T moves through the dock with the arrow keys;
  - Shift-click or middle-click opens a new window;
  - apps that need attention bounce in the dock;
  - USB drives can be ejected from the top bar;
  - right-click the top bar for Task Manager.
- **Smooth on fast screens.** The dock, top bar, windows and panels move at your screen's full speed, 120 or 144 Hz included.
- **Smart hiding.** The dock and top bar step aside when a window needs the space. Rest the pointer at the screen edge to bring them back; you can set how high and how wide that rest spot is.
- **Second monitor support, themes and animation speed.** All of it is in **Settings**, including following Windows' light and dark mode. After each update, a short **What's new** window shows what was added.

## 📁 Mac icons, step by step

1. In MacGlass, open **Settings > Appearance** and turn on **Mac icons**. This covers drives, This PC, the Recycle Bin and your own folders (Documents, Downloads and so on), and changes no Windows files.
2. Ordinary folders in Medium, Large and Extra large view keep Windows' look, because Windows draws them from one of its own files. To change those too, scroll to **Large folder icons (optional, advanced)**:
   - **Make a restore point** with the button there.
   - **Save your work.** File Explorer restarts.
   - Click **Replace…** and choose **Yes** when Windows asks for permission.
   - If some folders still look the same, restart the PC.

**To undo it**, use **Put Windows' back…** in the same place, **Settings > General > Restore Windows look**, or uninstall MacGlass. If Windows ever can't show its icons, open Terminal as administrator and run `sfc /scannow`; it puts Windows' own files back.

MacGlass replaces one Windows file (`imageres.dll.mun`) with a copy that holds its own icons, and keeps the original. Nothing needs downloading or turning off. If your antivirus objects, leave it on and skip this step. Skip it on a work or school PC too. A big Windows update may bring Windows' icons back; MacGlass tells you, and you can do the step again.

## ↩️ Going back to the normal taskbar

- **For a moment:** right-click the top bar → **MacGlass settings** to turn features off.
- **Completely:** Windows **Settings → Apps → Installed apps → MacGlass → Uninstall**. The Windows taskbar comes back exactly as it was.

## 💬 Feedback and problems

Please [open an issue](https://github.com/kodebuck/MacGlass-releases/issues). Tell us your Windows version and what happened. If you can, attach the log file: press Win+R, type `%LOCALAPPDATA%\MacGlass` and look for `run.log`. Have a look through it first: it lists the programs you use.

## Updates

Installed copies check for new versions on their own and update quietly when the PC isn't busy. From version 1.9.6 on, MacGlass installs an update only if it is signed with MacGlass's own key. Every version is listed under [Releases](https://github.com/kodebuck/MacGlass-releases/releases).
