<div align="center">

<img src="assets/logo.png" width="34" alt="NativeDock" />

# Native Dock

**Modern Dock for Windows 11**

A dock that takes over the bottom of your screen and gives Windows 11 the launcher it never had.
Magnifying icons, your pinned apps, and a tidy system tray in one floating pill.

<a href="https://apps.microsoft.com/detail/9P47W56Q8SZB?mode=direct">
  <img src="assets/microsoft-store-badge.svg" width="200" alt="Get it from Microsoft" />
</a>

<br/>

![Windows 11](https://img.shields.io/badge/Windows%2011-x64-1C1C1E?style=for-the-badge)
&nbsp;
[![GitHub release](https://img.shields.io/badge/Portable-GitHub%20exe-6E6E73?style=for-the-badge)](https://github.com/djekanovic/NativeDock/releases/latest)

<img src="assets/nativedock-v1.3.0.gif" width="820" alt="NativeDock demo: magnification, pin reorder, and auto-hide" />

</div>

---

## Install

**Microsoft Store is the recommended way to install NativeDock.** It stays updated with the rest of your apps, and you don't have to fetch a runtime yourself.

<div align="center">

<a href="https://apps.microsoft.com/detail/9P47W56Q8SZB?mode=direct">
  <img src="assets/microsoft-store-badge.svg" width="200" alt="Get it from Microsoft" />
</a>

</div>

Open it in the [Microsoft Store](https://apps.microsoft.com/detail/9P47W56Q8SZB?mode=direct) and install. On first launch the dock picks up the apps already pinned to your taskbar, so it feels familiar straight away.

To quit, open **Settings** from the gear in the dock and choose **Quit NativeDock**. Your Windows taskbar comes back exactly as it was.

### Portable exe

If you'd rather run a single file from [GitHub Releases](https://github.com/djekanovic/NativeDock/releases/latest):

1. Download **NativeDock.exe**.
2. Install the [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/8.0/runtime) if you don't have it. Windows will tell you if it's missing.
3. Run the exe.

Windows may warn you about an unrecognized app the first time, since this build isn't Store-signed. Choose **More info**, then **Run anyway**.

## What you get

**A dock that stays in front.** It holds its place above browsers, Explorer, and other windows, so
it doesn't disappear the moment you click into an app. Right-click an icon for a menu that matches
the dock, including **End task** when you need to force-close something.

**A dock that reacts to you.** Icons swell as the pointer sweeps across them, smoothly, without the
pill twitching. Magnification strength and reach stay under your control. Running apps carry a dot,
unpinned ones can show up while they're open, and dragging a pin slides the others into place.
Pins stay in sync with the Windows taskbar both ways, including Store apps with their real icons.
Chrome and Edge web apps pinned to the taskbar come along too, with a setting to hide them if you
want a cleaner dock.

**Your system tray, rebuilt.** The pill ends in a proper tray: input language, network, sound,
settings, hidden icons, and a clock with the date. Language, Wi-Fi, and the calendar open panels
drawn by the dock itself, so they match the pill instead of fighting it. Sound and settings hand off
to the real Windows quick settings pane, because brightness, cast, and accessibility belong to
Windows, and that pane is parked neatly above the dock rather than in the corner.

**Out of the way when it should be.** Full-screen apps and games get the whole screen, including
borderless windowed ones. Turn on auto-hide and the dock eases off the bottom of the screen,
then slides back the moment you point at the bottom edge.

**Yours to shape.** Icon size, magnification, corner radius, the gap from the screen edge, and
transparency are all live sliders, so you see each change as you drag. The dock follows your Windows
light or dark theme, or you can pin it to one.

## A closer look

<div align="center">
<img src="assets/desktop.png" width="900" alt="NativeDock sitting at the bottom of an ultrawide desktop" />
</div>

Hiding the Windows taskbar is optional. With it on, the dock is the only thing along the bottom of
your screen and it reserves the space maximized windows need.

<div align="center">
<img src="assets/settings.png" width="330" alt="The NativeDock settings window" />
</div>

Everything lives in one short Settings window: the version at the top, appearance underneath,
behavior below that, and a **Restore taskbar** button for the times you want the stock taskbar back
without quitting. The Store build updates from Microsoft Store. The portable exe offers a download
when a newer GitHub release is out.

## Good to know

- Windows 11 on x64, and the dock lives on your primary display.
- Settings and pins are kept in your profile, so removing the app leaves nothing behind but that folder.
- Hiding the Windows taskbar is a system-wide change while the dock runs. Quitting, or the **Restore taskbar** button, puts it back.

---

<div align="center">
<sub>© 2026 djekanovic</sub>
</div>
