<div align="center">
  
  <h1>MuziiNap<sup><img src="https://raw.githubusercontent.com/squiraldot/MuziiNap-Official/refs/heads/main/assets/muziinap_logo.png" height="20"></sup></h1>
  
  <p align="center">
    A YouTube Music client for Android with many features. Install and Explore for better Experience.</p>
<br>

**Download**
<div align="center">
    <a href="https://telegram.me/muziinap/3">
    <img src="https://raw.githubusercontent.com/squiraldot/MuziiNap-Official/refs/heads/main/assets/20260623_032118.png" width="160"></a></div>
  
  ![Latest release)](https://custom-icon-badges.demolab.com/github/v/release/squiraldot/MuziiNap-Official?include_prereleases&logo=muziinap-logo&style=plastic)
  ![stars](https://custom-icon-badges.demolab.com/github/stars/squiraldot/MuziiNap-Official?logo=star&style=plastic)</div>

> [!IMPORTANT]
> If you're in a region where YouTube Music is not supported, then MuziiNap isn't for you for now💔

<br>

___

<br>

<img src="https://github.com/squiraldot/MuziiNap-Official/blob/main/asset/20260624_145709.png" alt="MuziiNap">

<h1><img src="https://raw.githubusercontent.com/squiraldot/MuziiNap-Official/refs/heads/main/asset/20260717_182631.png" height="25"> MuziiNap</h1>  
A Long Description here of MuziiNap where we share all details of MuziiNap
<br><br>

> Feel the Love with... Music🎶💕!
<br>

## Features

### A. Music Discovery & Home
- **Personalized Home:** YouTube Music Home, authenticated Home, personalized recommendations, Quick Picks, mood-based discovery, genre-based discovery, new releases, music charts, country-specific charts, top music content and additional Home sections.
- **Home Content Management:** Pagination, configurable initial content count, content loading, skeleton loading, cached content, instant Home restoration, content language selection and loading-generation protection.

### B. Search & Discovery
- **Universal Music Search:** Song, playlist, album and artist search, search suggestions, categorized results, dedicated search results, query management, reset and result navigation.
- **Smart URL Search:** Automatic URL detection, YouTube and YouTube Music URL recognition, associated content opening and playback.
- **Search Experience:** Loading states, content navigation, search result management and URL-based discovery.

### C. Streaming & Audio Engine
- **Multi-Source Streaming:** YouTube Music InnerTube, YouTube Explode fallback, Piped fallback, multiple Piped instances, sequential source resolution and audio-only streaming.
- **Stream Quality Management:** Opus/AAC support, codec selection, high-quality preference, configurable quality, device-adaptive quality, network-aware selection and low-RAM optimization.
- **Advanced Stream Extraction:** YouTube player JavaScript extraction, signature deciphering, NSIG deciphering, player-script caching, PO Token integration, BGUtil HTTP PO Token provider and token caching.
- **Stream Reliability:** Stream URL and metadata validation, stream caching, cache expiry, resolver-version validation, request timeouts, playback failure recovery and authenticated stream requests.
- **Adaptive Audio Recovery:** AAC retry after decoder/renderer failure, playback circuit breaker, per-track retry limits, frozen-buffering detection and Visitor ID refresh.
- **Adaptive Buffering:** Network/device-based buffering policies, stream prefetch, playback preparation and automatic stream recovery.

### D. Music Player
- **Multiple Player Interfaces:** Mini Player, Standard Player, Gesture Player, expanded full-screen player and sliding player panel.
- **Playback Controls:** Play, pause, next, previous, seek bar, progress display, five-second forward/backward seeking, dedicated ten-second seeking controls, volume adjustment, volume up/down and mute/unmute.
- **Player Interactions:** Gesture controls, double-tap seeking, player animations, animated play/pause, player panel gestures, player dismissal and restoration.
- **Now Playing Experience:** Album artwork, dynamic artwork-based colors, artwork backgrounds, current song information, playback source information and song diagnostics.
- **Playback Modes:** Shuffle, repeat, single-song repeat, queue loop and radio-specific playback restrictions.
- **Audio Session Management:** Audio focus, interruptions, background playback, audio session synchronization, playback state synchronization and automatic next-song playback.
- **Playback Restoration:** Queue/session persistence, automatic last-session restoration, optional automatic player opening, playback lifecycle management and recovery.
- **Playback Optimization:** Skip silence, loudness normalization, keep-screen-awake and wakelock management.
- **Playback Feedback:** Playback errors, recovery messages and song information diagnostics.

### E. Queue & Radio
- **Queue Management:** Add to queue, play next, remove songs, clear queue, enqueue all, queue persistence, queue restoration and automatic next-track playback.
- **Queue Organization:** Reordering, drag-and-drop ordering, queue index playback, shuffle queue, shuffle restrictions, queue-loop restrictions and radio-mode restrictions.
- **Up Next:** Dedicated Up Next interface, queue navigation, current-song protection, queue transitions and next-song prefetch.
- **Music Radio:** Random Radio, artist-based radio, related-song discovery, automatic radio queue generation and radio playback mode.

### F. Music Library
- **Library Categories:** Library Songs, Playlists, Albums, Artists, Favourites/Liked Songs, Recently Played, Downloads and Cached/Offline music.
- **Library Bookmarks:** Playlist bookmarks, album bookmarks, artist bookmarks and bookmark removal.
- **Library History:** Recently Played tracking, automatic history updates, duplicate history handling, retention limits and history management.
- **Library Management:** Item counts, library refresh, favourite persistence and automatic favourite downloads.

### G. Playlist Management
- **Playlist Creation & Editing:** Create, rename, delete, add songs, remove songs, playlist metadata management and playlist counts.
- **Bulk Playlist Operations:** Add multiple songs, remove multiple songs and rearrange playlist tracks.
- **Playlist Organization:** Sort by name, date and duration, ascending/descending order, playlist search and playlist operation modes.
- **Playlist Playback:** Play playlist, shuffle playlist, enqueue playlist, play from a specific position and playlist-specific queue management.
- **Playlist Downloads:** Individual playlist download, download progress and download management.
- **Playlist Import:** JSON playlist import, file selection, file validation, large playlist handling and database persistence.
- **Playlist Export:** JSON export, CSV export, YouTube Music export and export file handling.
- **Playlist Sharing:** QR code generation, QR scanning, playlist URL sharing and external playlist navigation.
- **Playlist Restrictions:** Playlist blacklist management, blacklist reset and restricted playlist handling.

### H. YouTube & Piped Accounts
- **YouTube Authentication:** WebView login, session extraction, authentication validation, account information retrieval and session restoration.
- **YouTube Account Management:** Multiple accounts, account switching, active account selection, session expiry, account disconnect and session cleanup.
- **YouTube Secure Sessions:** Secure cookie storage, Identity Token storage, Visitor Context restoration, authentication interceptors and authenticated API requests.
- **YouTube Music Integration:** Personalized Home, listening history, liked playlists, adding songs to playlists and playback tracking.
- **Piped Authentication:** Piped login, custom instance URL, HTTPS validation, instance validation, bearer-token authentication and secure token storage.
- **Piped Account Management:** Account unlink, logout, relink, credential cleanup and instance configuration.
- **Piped Playlist Integration:** Retrieve playlists, synchronize playlists, add songs, import playlists into the library and blacklist management.
- **Account Security:** CredentialVault, Android Keystore-backed storage, Hive legacy credential migration, write verification, sensitive metadata sanitization and secure credential cleanup.

### I. Downloads & Offline Music
- **Music Downloads:** Individual downloads, playlist downloads, download queue, progress tracking, cancellation and download management.
- **Download Notifications:** Progress notifications, success notifications, failure notifications and download status.
- **Download Formats:** M4A, Opus and configurable file format selection.
- **Download Storage:** Custom download location, location reset, downloaded metadata persistence and file management.
- **Offline Playback:** Downloaded song playback, offline library, cached music playback and automatic caching while playing.
- **Cache Management:** Cache expiry, cache limits, cache trimming, current/queued song protection and image cache clearing.
- **Download Extras:** Album artwork downloading, downloaded file export, downloaded file removal and automatic favourite downloads.

### J. Lyrics System
- **Lyrics Retrieval:** Automatic lyrics lookup, LRCLIB, NetEase fallback, YouTube Music fallback and lyrics refresh.
- **Lyrics Types:** Synchronized lyrics, plain lyrics, timestamp-based lyrics and word/line highlighting.
- **Lyrics Synchronization:** Current lyric highlighting, previous/current/next line display, active lyric index, timeline parsing and synchronization offset.
- **Lyrics Management:** Lyrics caching, force refresh, preserve existing lyrics on refresh failure and manual lyrics reload.
- **Lyrics Customization:** Font selection, font size, multiple font families, Hindi/Gujarati font resources, bold active lyrics, alignment and highlight direction.
- **Lyrics Import & Sharing:** LRC import, TXT import, lyrics quote cards and quote export.
- **Lyrics Interface:** Lyrics loading indicators, unavailable states and timeline presentation.

### K. Android Lyrics Widget
- **Native Home-Screen Lyrics Widget:** Previous, current and next lyrics, active lyric index, playback position synchronization and empty-state handling.
- **Widget Synchronization:** Automatic refresh, lyric loading, widget update coordination, retry mechanism and playback state synchronization.
- **Native Communication:** Kotlin MethodChannel integration, widget update publisher, event synchronization and Flutter-to-Android communication.

### L. Equalizer & Audio DSP
- **Advanced Equalizer:** Native Android equalizer, custom graphic equalizer, parametric equalizer, ten-band graphic EQ and adjustable filter bands.
- **Parametric EQ:** Low-shelf, peaking and high-shelf filters, frequency, gain, Q-factor, filter enable/disable, add/delete bands and maximum-band limits.
- **Equalizer Controls:** Preamp, live preview, real-time band adjustment, graph-based gain adjustment, reset and apply configuration.
- **Audio DSP Effects:** Bass Boost, Dynamic Bass, Loudness, Compressor, Limiter, Stereo, Surround and MuziiNap SoundFX.
- **Native Audio Engine:** Custom PCM audio processor, biquad processing, DSP processing chain, native audio effects, clipping protection and limiter.
- **AutoEQ:** Profile catalogue, profile search, source/rig information, target selection, profile loading, parametric filter generation, profile application and saving to presets.
- **EQ Preset Management:** Create, save, rename, duplicate, delete, apply, preview, import, export and share presets.
- **Preset File Handling:** Preset validation, shared-file import, import preview, metadata display and error handling.
- **Audio Visualization:** Spectrum analyzer, EQ curve visualization, combined spectrum/EQ view, peak detection, smoothing, peak clearing and live visualization.

### M. Song Information & Sharing
- **Song Information:** Song ID, title, album, artist, duration, codec, bitrate, loudness and detailed metadata.
- **Song Actions:** Download, start radio, view artist, go to album, open in YouTube, open in YouTube Music and sleep timer access.
- **Song Sharing:** Share song, copy link, canonical song URL generation, QR generation and QR sharing.
- **Deep Links:** Incoming song URLs, YouTube links, YouTube Music links, playlist links, album links, artist links, Android intents and direct playback.
- **External Navigation:** Open associated content externally, YouTube playlist picker and YouTube Music playlist selection.

### N. Import, Export & Backup
- **Playlist Data Transfer:** JSON import/export, CSV export, YouTube Music export and playlist file validation.
- **Equalizer Data Transfer:** Preset JSON/file import, export, sharing, validation and preview.
- **Downloaded Music Export:** Export downloaded files from internal app storage to external storage.
- **Application Backup:** Backup creation, settings backup, playlists backup, login data backup, optional downloaded music inclusion and file selection.
- **Application Restore:** Backup file selection, data restoration, settings restoration, playlist restoration, login restoration, overwrite handling and restart-based application.
- **Backup Processing:** Compression, background isolate processing, progress indicators, backup validation and restore error handling.

### O. Sleep Timer
- **Sleep Timer System:** Duration-based timer, remaining time, preset duration, add five minutes, cancel timer and timer status.
- **Automatic Sleep Actions:** End-of-song timer, automatic playback pause and timer cancellation.

### P. Themes & Personalization
- **Theme System:** Dynamic theme, dark theme, light theme, system theme and artwork-based dynamic player colors.
- **Language System:** App language selection, content language selection, JSON localization, English/Hindi localization, international language resources and language switching.
- **Typography:** Multiple font families, Hindi and Gujarati font support and lyrics-specific typography.
- **Player Personalization:** Standard/Gesture player selection, bottom navigation toggle, player behavior and auto-open preferences.
- **Interface Preferences:** Transition animation toggle, slidable action toggle, navigation behavior and visual customization.

### Q. Navigation & User Experience
- **Application Navigation:** Home, Search, Library and Settings navigation, bottom navigation, side navigation and animated navigation.
- **Screen Experience:** Animated transitions, shimmer loading, responsive player panel, scroll-to-hide behavior and custom expansion tiles.
- **UI Components:** Custom dialogs, snackbars, notifications, image caching, loading states and interactive controls.
- **Keyboard & Gesture Support:** Keyboard shortcuts, player gestures, panel gestures and interactive touch controls.

### R. Settings & Device Management
- **Playback Settings:** Background playback, playback restoration, stop music on task clear, keep screen awake and player behavior.
- **Streaming Settings:** Streaming quality, network/device adaptive policies and audio optimization.
- **Download Settings:** Download location, download format, cache songs and automatic download preferences.
- **Home Settings:** Initial content count and Home content caching.
- **Device Permissions:** Storage permissions, notification permissions and battery optimization handling.
- **App Maintenance:** Clear image cache, reset settings, location reset and device compatibility handling.

### S. Support & Donations
- **Supporter System:** Donation screen, public supporters feed, supporter names, messages, donation amounts, currencies and timestamps.
- **Supporter Data Management:** Website API integration, pull-to-refresh, retry on failure and last successful snapshot retention.

### T. Updates & Application Integrity
- **Update Checker:** GitHub release metadata checking, semantic version comparison, stable release filtering, draft/prerelease filtering and version comparison.
- **Update Notifications:** New version notification, release notes display, startup checking and concurrent request coalescing.
- **APK Distribution:** Telegram APK download destination and external download navigation.
- **APK Integrity:** Signing certificate fingerprint, runtime signer checking, APK integrity checking and trusted signing identity.
- **Release Protection:** Dart AOT obfuscation, R8 minification, resource shrinking, ProGuard rules and encrypted symbol archives.
- **Build Verification:** SHA-256 checksums, APK signature verification, signer fingerprint comparison and embedded-symbol rejection.

### U. Background Services & Native Android
- **Android Media Services:** Foreground media playback, background runtime, media notification controls and audio session management.
- **Native Audio Integration:** Android equalizer, PCM DSP, audio effects and Kotlin/JVM audio processing.
- **Android Widget Integration:** Native Lyrics Widget, MethodChannel, widget update communication and playback synchronization.
- **Native Security:** APK integrity verifier, Android Keystore and secure credential integration.
- **Background Download Infrastructure:** Runtime download processing, progress management, cancellation and lifecycle-aware services.
- **Android Auto:** Android Auto media integration.

### V. Automation & Reliability
- **Automatic Playback:** Next-track playback, queue transitions, stream prefetch and session restoration.
- **Automatic Library Management:** History updates, favourite downloads, playlist synchronization and cache management.
- **Authentication Recovery:** Session recovery, credential migration, secure cleanup and account-state handling.
- **Network Reliability:** Request timeout, retry handling, source fallback and network failure recovery.
- **Concurrency Protection:** Single-flight operations, request generation protection, asynchronous operation management and lifecycle-aware services.
- **Diagnostics:** Error reporting, playback diagnostics and background-service health monitoring.

### W. Development, Testing & CI/CD
- **Flutter Build System:** Android debug APK, release APK, universal APK and ABI-specific APK generation.
- **Automated Testing:** Flutter unit tests, widget tests, Kotlin DSP unit tests and Android native tests.
- **Code Quality:** Dart analyzer, Flutter tests, Android debug compilation and Isar code generation.
- **Release Security:** Release signing validation, APK signer verification, AOT obfuscation, R8 mapping retention and native debug-symbol packaging.
- **Secure Symbol Management:** Dart symbol archives, R8 mappings, encrypted symbol storage, decryption verification and build-specific recovery.
- **Artifact Management:** APK artifact publishing, checksum generation, checksum verification and release artifact packaging.
- **GitHub Actions:** Code quality workflow, Android APK workflow, Android build/package workflow, automated builds and manual workflow dispatch.

### Consolidation Result
- **518:** Original individual entries.
- **126:** Consolidated parent features.
- **Original functionality:** Preserved in meaning across the consolidated groups.

This consolidated registry organizes the original 518 entries into 126 broader feature groups. It is not an exact one-to-one traceability audit; implementation verification should map the original sub-features against their parent features.

**Final Note:** This is a consolidated feature registry, not a feature removal list. Previously documented-only or partially verified capabilities are also included. Actual implementation status must be verified separately against the main branch.

## Showcase

<p float="left">
  <img src="" width="200" />
  <img src="" width="200" />
  <img src="" width="200" />
</p>
<p float="left">
  <img src="" width="200" />
  <img src="" width="200" />
</p>

<h2><img src="https://cdn.simpleicons.org/quicktime/Blue" height="15"> Quick Tips!</h2>

#### If MuziiNap isn't showing in Android Auto?

1. Go to Android Auto's settings and tap multiple times on the version in the bottom to enable developer settings
2. In the three dots menu at the top-right of the screen, click "Developer settings"
3. Enable "Unknown sources"

## Disclaimer

This project and its contents are not affiliated with, funded, authorized, endorsed by, or in any
way associated with YouTube, Google LLC, Innertune Media Inc., or any of its affiliates and
subsidiaries.

Any trademark, service mark, trade name, or other intellectual property rights used in this project
are owned by the respective owners.
