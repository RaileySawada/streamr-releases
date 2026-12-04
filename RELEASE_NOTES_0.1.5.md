# Streamr 0.1.5

A refreshed desktop interface with more compact controls, clearer playback tools, and reduced rendering work across large catalogs.

### Highlights

- Refined the desktop frame, sidebar, search, Settings, About, and light and dark surfaces.
- Made inputs and selection fields more compact and aligned adjacent controls. Short selection menus open directly; longer lists include search.
- Refreshed the player layout and episode queue with episode artwork, titles, release dates, and clearer active-episode styling.
- Refined the library charts and daily activity heatmap with fixed-size day boxes and shared weekday labels.
- Improved carousel arrow visibility and centering while preserving navigation controls.

### Responsiveness and fixes

- Reduced repeated library reads and watchlist lookups.
- Reduced repeated catalog deduplication work and limited mounted cards in large result lists while retaining keyboard access.
- Sized artwork for its displayed use and prioritized visible images.
- Reduced scrollbar layout reads and React updates during scrolling.
- Avoided unnecessary playback UI updates and deferred collapsed title details.
- Preserved the player iframe when entering and leaving fullscreen.

### Download and update

Choose the installer matching your Windows computer:

- Intel / AMD 64-bit: `Streamr-Setup-0.1.5-x64.exe`
- Windows on ARM: `Streamr-Setup-0.1.5-arm64.exe`

Requires Windows 10 or Windows 11 and an internet connection for catalog browsing and playback. Existing local library data and preferences are retained. You can export a JSON backup in Settings before updating.

Installed builds check for published updates and offer a user-controlled restart after downloading. Both architecture manifests and their matching blockmaps must accompany this release.

### Limitations

- Windows installers are unsigned.
- Playback availability and buffering depend on the selected external provider.
- Performance varies by hardware; this release does not guarantee operation within 500 MB of RAM.
