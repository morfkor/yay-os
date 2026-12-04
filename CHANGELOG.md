# Changelog

## 2026-12-04

### Chat page
- Messages are now chat bubbles: everyone else's on the left with avatar, name and time; yours on the right in blue. All bubbles use the same padding.
- The chat fills the screen like an app: no page title, no footer, and the page itself no longer scrolls. The input box sits on the bottom edge of the screen; only the messages scroll.
- Newest messages are visible straight away on desktop.
- "Here now" is a small "● N here now" chip in the top-right corner of the chat. Hover or tap it to open the list of who's here. The count is computed in CSS.
- The input box has a soft top shadow, and messages fade out at the top edge to show they scroll.
- The chat opens at the newest message and keeps following new ones while you're at the bottom (snap point on the last message; the forum's script scrolls before it renders Markdown).
- "0/2000 · Markdown supported" is a quiet line under the input box.
- The Buddies strip is hidden on the chat page (the buddies button stays on phones).
- On phones the chat runs edge to edge, without side margins or rounded corners.

### Mobile
- Between 601 and 760px the search field stays a full input in the top bar row instead of taking its own full-width row (at 600px and below it is still the icon button).
- Text fields use 16px text, so iPhone Safari no longer zooms in when you tap one (that pushed the Send button off-screen).
- The top bar scrolls with the page on phones instead of sticking (iOS 26 Safari can't tint the status bar for a sticky bar).
- Menu, bell and account dropdowns open on top of the content instead of behind the categories (iOS Safari layering fix).
- The menu icon is a hamburger and follows light/dark mode.
- The avatar in the account button is centred.
- The buddy badge, points and +1 fit next to each other.
- The footer is stacked in three rows.

### Everywhere
- The frosted top bar spans the full browser width and shows a soft shadow once you scroll (desktop).
- The "{Yay OS}" label above page titles is gone.
- Vimeo videos show at full post width in 16:9 instead of a 150px strip.
- Both footer links use the same colour.
- The ring around the bell's notification count is dark in dark mode.
