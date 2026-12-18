# Changelog

What changed in each version of Meridian, newest first. The version number is the one in `skin.json`.

## 1.5.0 - 2026-12-18

### Added

- **Folder** value for the **Library sidebar** option (Left rail only). Library becomes a folder in the left sidebar: pressing it opens the Library with the game list unfolded right under it, and the items after it move to the foot of the sidebar. Pressing Library again on Library home folds the list away and the page takes the full width. Millennium's settings pages (General, Themes, Quick CSS, Plugins, Updates, Logs) unfold the same way under the Millennium item, in place of the page's own list. An open folder is a rounded card around the item and its contents. A chevron on each item also folds and unfolds it, and the choice is remembered.
- **Millennium** item in the navigation, under Downloads, in both layouts. It opens Millennium's settings and is the highlighted item while they are open.
- **Millennium settings** page restyled: its page list is a section menu on the page color instead of a second dark sidebar, the page is a readable column, each section's rows form one card with thin lines between them, and dropdowns, fields and buttons share one height.
- A theme's **options sheet** (Millennium > Themes > a theme's menu > Configure) follows the theme in light and dark mode instead of Steam's dark slate, as a floating panel with rounded corners, level with the top of the page and a gutter off the window's edges. Each option's name and dropdown share a line, with the description across the row under them.

### Changed

- `libraryroot.custom.css` (over 2,700 lines) is split into one file per area in `libraryroot/` (`global`, `chrome`, `content`, `bottom-bar`, `menus`, `dialogs`, `millennium`, `toasts`, `library`, `game-page`, `library-home`, `downloads`). `libraryroot.custom.css` now only imports them, in the old order, so every rule and the cascade are unchanged: the 410 rules Steam receives after Millennium's name mapping are identical before and after the split.

### Fixed

- **Settings > Storage** in light mode: the drive bar's legend, the game names and sizes, the list header and sort button, and the drive picker's rows were white on white; the free-space stripes, the drive settings button and the checkboxes were dark slate. All follow the theme now.
- **Settings > Game Recording**: the three mode cards were dark slate panels, the chosen one a grey with pale text. They are cards like the other settings rows, the chosen one tinted with the accent and ringed, with radio dots in the accent.
- **Settings pages clipped rings on the left**: the page's scroll boxes cut off anything drawn past the content's left edge, so the chosen recording card's ring (and focus outlines on left-edge fields, here and in Millennium's settings) showed on the right but not the left. They now have 4px of room on the left; the content doesn't move.
- **Note editor** (a game's Notes): the writing area was a black #111 box with pale text whatever the theme, most toolbar icons were drawn white (invisible on the light buttons), and Delete and Close sat at half opacity. The writing area is a field like the text fields, with an accent ring while typing; the icons use the button's text color, a format that is on is tinted with the accent, and the two buttons are solid.
- Checkboxes everywhere are a field like the text fields, filled with the accent when ticked, instead of a black square with a pale tick.
- The game's icon and name under each **What's New** card were near-white on a pale chip in light mode. They now use the theme's muted text on a raised chip.
- Steam's classes now have scrambled names, which Millennium maps back for themes. Its map misses the Library's wrapper around the game list, so the Library sidebar options that named it stopped working: In the rail left an empty block above the list, and Blended, Top bar and Top tabs lost their frame colors. They no longer name that wrapper.
- Buttons no longer show a dark square shadow behind their rounded corners. It came from a square layer Steam puts under every button.
- Dropdown lists in light mode showed near-white text on the white list. The rule for their rows named a class Millennium no longer maps; it now picks the rows by position.
- Clicking the game list's scrollbar no longer draws an accent ring around the whole list; that rule had stopped matching after Steam's class renames. An open dropdown list no longer has an accent ring around it either.
- The game page's background is the theme's again instead of Steam's dark grey (its rule named a class Steam dropped), so light mode no longer shows a dark page behind the cards. Feature icons in the game info panel (Single-Player, Family Sharing...) no longer vanish on the light card, and the comment box buttons, big news card titles and end-of-feed rule in Activity follow the theme.
- The game list's **back to top** button (beside the view picker, once the list is scrolled) is an arrow on a tile matching the picker, instead of a blank grey square.

## 1.4.0 - 2026-11-27

### Added

- **Appearance** option (Theme tab): **Dark**, **Light**, or **Follow system**, which matches the Windows app mode and switches the moment you change it. Light mode is `modes/light.css`: only the color variables change, to white panels on a zinc-100 frame, zinc-950 tints for hover and hairlines, Tailwind's lighter shadows, and a darker step of your accent (`blue-600`, `emerald-700`, `amber-700`, `violet-600`) so accent text keeps at least 4.5:1 contrast on white. It covers the main window, menus, dialogs, the friends and chat windows, and the Store and Community pages. Big Picture stays dark (`modes/dark.css`).
- **Surface tint** option (Theme tab): **None**, **Subtle** or **Strong**. The backgrounds take on a little of your accent color, in dark and light mode.
- Store and Community pages get the same hairline and rounded top-left corner as the Library's panel, so they no longer look cut off beside the navigation. Page edges everywhere use a new `--mr-edge` color that is easier to see, in both modes, drawn 2px wide (`--mr-edge-w`) so the rounded corner shows. With Steam's address bar on, the bar sits on the navigation's ground and the page's corner starts below it, instead of a second corner cutting a notch under the bar.
- The page is now a card: an 8px gutter of window chrome (`--mr-gutter`) on its right and below it, an edge on all four sides and all four corners rounded, in both layouts and every Library sidebar option. On Store and Community pages the page's own scrollbar becomes that right gutter, on the chrome color.
- **Steam Settings** window styled: the page list on the chrome color with a filled selected page, the page on the panel color, settings rows as cards, toggles in the accent with a visible off track, and readable dropdown values. Steam's blue focus gradient along the top edge of dialog windows is gone.
- Store top bar restyled: the theme's chrome color instead of Steam navy, a plain search field, and Cart as the one accent button. Its class names are scrambled, so the rules use attributes Valve keeps stable.
- Store game page: Follow / Ignore and the playtime box are cards, "In library" is a green status strip, Play Now is the accent button, and the right column's blocks are cards.

- **Navigation menus open on right-click**, in both layouts. Right-click Store, Library, Community or your profile for its menu; passing the pointer over them no longer pops one open. A left click still opens the page, and moving away closes the menu.

### Fixed

- Store text that stayed white in light mode: the front page's section titles, "See more" links, the New Releases / Top Sellers tabs and their rows and preview (Valve renamed these, so the old rules missed them), tag chips, the footer, the game page's franchise banner, system requirement labels, controller rows and review filters, the search page's filters, sort box and result rows, and the wishlist heading.
- **Wishlist** and **Your Personal Calendar** follow the theme instead of Valve's navy, in light and dark: rows, prices, search box, pickers and the top bar. These pages are Valve's newer Store, styled in the new `store-react.css`. Its grey scale and text roles are remapped to the theme, so anything built on them follows too. Where those pages hard-code navy on scrambled class names, the file repeats Valve's selectors with theme colors. If Valve renames them, those parts go back to Valve's navy, which stays readable.
- Text that used Steam's own colors now uses the theme's, so it reads in light mode. Dark mode looks the same. This covers game names in the Library list by state (installed, running, updating), the game page's tab strip, review prompt, news cards, activity feed and sticky header icons, the Downloads section titles and graph legend, the bottom bar's slate bevel, and the Store's text, links, headings and review scores.
- The game preview card that opens on hover no longer has a grey band under its screenshot in light mode, and hover and selected fills are a step stronger in light mode so they show on white.

## 1.3.2 - 2026-11-27

### Fixed

- **Downloads card** at the bottom of the left rail can be clicked anywhere on it. Steam listens for clicks on the content inside the card, and the theme had put the card's padding outside that content, so clicks near the edges did nothing even though the whole card lit up on hover. The padding is now on the clickable part. The card looks the same.

### Changed

- **Big Picture**: the Steam menu and Quick Access menu now match the theme. They are separate windows that Millennium does not style, so `bigpicture.custom.js` copies the theme's stylesheets into them. `bigpicture.custom.css` also restyles the Home and Library tiles, the game page (Play / Install button in the accent color, flat page ground) and Settings (selected page marked like the desktop sidebar, one setting per rounded row), and replaces Steam's ALL CAPS labels with sentence case.

## 1.3.1 - 2026-11-15

### Fixed

- **In the rail** no longer leaks into pages that are not the Library. Each rule now waits for Steam's `Library` marker on the content container, which only Library and game pages carry, instead of only looking for the game list in the window. The Store and Community web views keep the rail beside them again, and the Millennium settings page is no longer drawn under the navigation.

## 1.3.0 - 2026-11-15

### Added

- **Library sidebar** option (Layout tab in the theme settings), for where the Library's game list goes:
  - **Side panel**: its own column inside the page, as before. This is the default.
  - **Blended**: on the same dark ground as the navigation, with no line between them.
  - **In the rail**: inside the left sidebar, under the navigation items, so the Library has one sidebar. The sidebar is a little wider with this choice. Left rail only.
  - **Top bar**: Home, the collections button, the view picker and search in a row above the page, with the game list as a drop-down. Works with both navigation layouts.
- `sidebar/blended.css`, `sidebar/in-rail.css` and `sidebar/top-bar.css`, one for each new choice.
- Screenshots and a feature summary in the README.
- This changelog.

### Changed

- `layouts/rail.css` and `layouts/tabs.css` now set `--mr-layout`, so the Library sidebar stylesheets can tell the two navigation layouts apart.

### Removed

- The README no longer says the Downloads item is only in the left sidebar. It is in the Top tabs row too.

## 1.2.0 - 2026-11-15

### Changed

- Both navigation layouts share one design. Library, Store, Community, Downloads and your profile are the same icon-and-label items in the left sidebar and in the top row, and the page you are on is filled in.
- **Top tabs** is now a full layout (`layouts/tabs.css`): the navigation row sits on the same dark ground as the title bar. In the Library the game list is a sidebar on that dark ground, and the page beside it gets the rounded corner.
- Home and the collections button in the Library are drawn like the navigation items.

### Fixed

- An editor warning about `-webkit-mask` in `libraryroot.custom.css`.

## 1.1.0 - 2026-11-14

### Changed

- The look now comes from Tailwind CSS v4's default theme: zinc greys, 400-step accent colors in OKLCH, its corner radius scale, translucent borders, soft focus rings, and Geist for type.
- Every color, corner radius, shadow and font moved into `tokens.css`, which all the stylesheets import.
- The left sidebar layout became an app shell: the title bar and the sidebar share one dark ground, and the page is an inset panel with a rounded corner.
- The friends list and chat, Store and Community pages and Big Picture were restyled with the same values.

## 1.0.0 - 2026-11-09

- First version. A left sidebar for Store, Library, Community and your profile, or Steam's own top tabs.
- Four accent colors: Blue, Mint, Amber and Violet.
- Styles for the main window, Library, game pages, Downloads, menus, dialogs, the friends list and chat, Store and Community pages and Big Picture.
