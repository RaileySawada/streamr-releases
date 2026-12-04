# What's new in Streamr

Changes to the desktop app, collected in one place.

For installers and version-specific notes, visit **[Releases](../../releases)**.

---

## 0.1.5 · Desktop polish and responsiveness

- Refined the desktop shell, light and dark surfaces, compact selection fields, search, Settings, and About.
- Refreshed the player and episode queue while preserving fullscreen playback continuity.
- Refined library charts and the fixed-size daily activity heatmap.
- Reduced repeated catalog and library work, bounded mounted cards in large lists, and sized visible artwork.
- Reduced scrolling and playback UI updates; fixed carousel icon alignment.

## 0.1.4 · A cleaner app and viewing journal

- Removed the custom title panel, sidebar search entry, and duplicate topbar library button; moved the Streamr logo to the sidebar.
- Added a responsive, GitHub-style daily activity calendar with searchable month selection and daily details.
- Added a monthly activity area chart with searchable 6- and 12-month ranges, plus completion and library-mix charts.
- Saved daily activity locally and included it in version 3 JSON backups.
- Refined chart spacing and layouts for narrower app windows.

## 0.1.3 · Window and episode continuity

- Removed the native minimize, maximize, and close controls from the app title bar.
- Added fullscreen and close controls beside the sidebar theme switch.
- Added keyboard shortcuts for search, navigation, player controls, app fullscreen, and closing Streamr, with a reference in Settings.
- Kept the player mounted between episodes and while a new season loads, preserving fullscreen.
- Reset episode progress correctly and resume only when the selected episode has saved progress.

## 0.1.2 · Fullscreen playback

- Fixed fullscreen playback to fill the window, hide Streamr headings, and exit with Esc.
- Kept the fullscreen guidance visible for 3.5 seconds.
- Made the Next episode prompt compact and show it only during the final 30 seconds when the player reports progress.
- Added Railey Dela Peña as the publisher in Windows installed-app details.
- Kept the existing app identity and local library across the update.

## 0.1.1 · Player and updates

- Background update downloads with a dismissible notification and user-controlled restart.
- A changelog dialog shown once per installed version.
- Fixed Electron player fullscreen and compacted the season/search controls.
- Fixed Everything search requests, including those from installed v0.1.0 apps.
- Moved the episode queue and season selection beside the player for episodic titles.
- Grouped watchlist, watched status, and server selection below the player.
- Kept the synopsis visible and collapsed additional title details by default.
- Removed duplicate synopsis content and adapted the watch layout for narrow windows.

## 0.1.0 · Initial release

- Automatic checks for stable releases after startup and every six hours in installed Windows builds.
- Settings controls to check, download, and restart to install an update.
- Download progress and clear messages for unavailable releases or connection problems.
- Separate update metadata for x64 and ARM64 installers.
- Public release downloads; the source repository can remain private.

Install this first release manually. The checker requires the release assets and matching metadata to be published.

### Discover more

- Combine genre and year filters for movies, TV series, and anime.
- Sort by popularity, highest rating, newest releases, or oldest releases.
- Browse additional results with infinite scroll.
- Explore expanded TMDB information, including cast, crew, production details, country ratings, images, and reviews when available.

### Settle in

- Choose between three playback providers: VSEmbed, VidLink, and VidSrc.
- Save individual titles' playback server selections.
- Continue watching from saved progress when the provider reports playback updates.
- Export and import your watchlist, history, progress, searches, and preferences.

### Make it yours

- Choose light, dark, or system appearance.
- Use a circular theme reveal on supported graphics configurations, with an immediate change for reduced motion or software graphics.
- Keep your preferred window position, normal size, maximized state, and fullscreen state across launches.
- Install using a compact Windows setup wizard with Streamr branding.

### Release notes

- Windows 10 and Windows 11 installers are available for x64 and ARM64 builds.
- Installers are currently unsigned.
- Automatic checks are included; downloads and installation require your action.
- Title information and playback features depend on the external services providing them.

---

Use [the release notes template](./RELEASE_TEMPLATE.md) when publishing the next version. Add its confirmed changes above this entry.
