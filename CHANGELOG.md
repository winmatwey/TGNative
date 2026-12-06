# Changelog

## 2.0.17.1

### Fixed
- **Localization:** all remaining Russian phrases are now translated when the interface language is English: story composer, IPA export screens, call history labels, "last seen" statuses, media placeholders, error messages, login log and plugin template. Technical errors and debug logs are now in English.
- **Dates:** month names and dates in the chat list, date separators and chat export now follow the interface language (they were always Russian).
- **Build:** the target now lists its source folders explicitly (`App`, `Auth`, `Chats`, `Network`, `Plugins`, `UI`) and excludes the Markdown docs. This fixes the Swift Playgrounds error "PluginScreens.swift not in a target".

### Added
- **Keyboard layouts API for plugins:** `keyboard.addLayout({ code, name, rows, locale })` adds a layout to the on-screen keyboard (exactly 3 rows of letters, up to 14 keys per row, no repeated keys in a row, up to 20 layouts per plugin). The language key cycles RU → EN → plugin layouts.
- **Keyboard Languages plugin:** 12 layouts — Ukrainian, Belarusian, Kazakh, German, French, Spanish, Italian, Polish, Turkish, Arabic, Hebrew, Greek.
- **Language pack:** `TGNative-Languages.nativepack` now has 16 languages (added Italian, Portuguese, Polish, Turkish, Dutch, Czech, Indonesian, Arabic, Chinese, Japanese, Korean, Hindi).

## 2.0.17

### Fixed
- **Comments:** fixed the `MSG_ID_INVALID` error. The "Comments" button is now shown only when a discussion group is currently linked to the channel. Old posts keep a stale comments trace after the discussion is unlinked, which made the button lead nowhere. If a post has no thread, a clear message is shown.

### Added
- **Language packs (`.nativelang`):** JSON format `{ format, code, name, base, strings }`. Install from a `.nativepack` (Settings → Plugins) or directly in Settings → Language (**+**), select in language settings and Appearance, delete by swiping. Missing phrases fall back to the base language (English by default).
- **Plugin packs:** plugins from a `.nativepack` are grouped under one collapsible header with a master "enable all" switch. Remove a whole pack with a long press on the header. Installing a pack now reloads plugins once instead of dozens of times.
- Plugins and languages inside a `.nativepack` are read from the `plugins/` and `languages/` folders (`.nativeplugin`, `.nativelang`).

## 2.0.16
### Fixed
- Error "The file couldn't be opened because it isn't in the correct format" when loading a `.nativepack`. The file was read only as UTF-8 text. Text (UTF-8/UTF-16), ZIP archives (all inner `.js` files are installed) and gzip are now supported. For an unknown format, its signature (first bytes) is shown.

## 2.0.15
### Added
- **Own API ID** block on the login screen. The built-in API ID is shared by many users and Telegram sometimes limits it (`API_ID_PUBLISHED_FLOOD`). You can enter your own API ID and API hash from my.telegram.org; the block expands automatically on this error. The key is stored on the device and **Reset** returns the built-in one.

## 2.0.14
### Fixed
- The plugin upload dialog now lets you pick `.nativepack` files (the system picker used to grey out everything except `.js` and text). The file type is checked by extension. A `.nativepack` file is installed as a plugin.

## 2.0.13
### Added
- **Channel comments:** posts with discussion enabled get a "Comments" / "Leave a comment" button (also in the post menu). The thread opens as a chat: read, reply, and send text, media and stickers. If you are not in the discussion group, sending a comment joins it automatically, as in the official client.
- Channel info has a "Discussion" row that opens the discussion group chat, with a "Join chat" button if you are not a member.

### Fixed
- Pinned chats no longer disappear on refresh. The pin list is stored separately, the order comes from the server (it used to be sorted by date), and a new pin goes to the top.
- The chat list, including pins, is cached to disk: it is visible right after launch and refreshed in the background. Chats that no longer exist on the server are removed after a full sync.
- Background refresh: polling the chat list is no longer blocked by long loading of other chats, archive, folders and stories; they update in separate tasks.

## 2.0.12
### Fixed
- Compilation error in `ChatView`: "Actor-isolated property 'peers' can not be referenced from the main actor". Peer data is now requested from `AuthFlow` with `await` and cached in the chat model.

### Changed
- App version bumped to 2.0.12.
- Added `CHANGELOG.md`.
