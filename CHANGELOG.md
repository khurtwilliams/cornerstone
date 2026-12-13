# Changelog

All notable changes to this project will be documented in this file.

## [1.1.20] - 2026-12-13

### Fixed
- Fediverse quote posts now appear in the comment list
- The comment count heading no longer includes likes and reposts

## [1.1.19] - 2026-12-13

### Fixed
- Removed the circle bullets from the header drop-down menu

## [1.1.18] - 2026-12-13

### Changed
- The footer menu supports drop-downs

## [1.1.17] - 2026-12-13

### Changed
- The Footer Menu is now displayed between the copyright line and the RSS link

## [1.1.16] - 2026-12-07

### Fixed
- Single posts: only one divider line between the tags and the comments. The post's own bottom border is dropped there, since the comments area (or the previous/next links) already draws a top border

## [1.1.15] - 2026-12-07

### Fixed
- Fediverse likes and boosts no longer appear twice. The theme's Fediverse Interactions box is shown only when the Webmention plugin isn't showing its own Likes/Reposts lists (plugin off, or its "separate" or "facepile" setting off)

## [1.1.14] - 2026-12-07

### Changed
- Even tighter comments: smaller padding, gaps and paragraph spacing; 40px avatars (32px on replies) instead of 50px; name and date sit closer together

## [1.1.13] - 2026-12-07

### Changed
- Replies are indented 27px inside the parent comment's box, with no vertical rule (18px on phones)

## [1.1.12] - 2026-12-07

### Changed
- Tighter comment list: smaller boxes and gaps, no trailing paragraph margin, and a smaller "N comments" heading
- Replies show as an indented thread with a rule on the left instead of a second box. The indent is 9px instead of 76px (the browser's list padding was being added to the theme's margin)
- Each reply thread no longer ends with about 63px of empty space

### Fixed
- Empty paragraphs left by block-editor comments are hidden

## [1.1.11] - 2026-12-07

### Fixed
- The comment form heading always reads "Leave a Comment". It used to switch to "N comments on <title>" once a post had comments, which repeated the count shown above the comment list

## [1.1.10] - 2026-12-07

### Changed
- Desktop header is a single row of about 78px: site title and tagline on the left, menu on the right (previously about 170px, stacked). It stays sticky. Phones keep the existing stacked header with the Menu button
- The last menu item's dropdown opens leftward so it stays on screen
- Previous/next post links: margins and padding cut to about a third, so the section is about 115px tall
- Footer widgets: 2rem of padding instead of 3rem; less padding below the main content

## [1.1.9] - 2026-12-07

### Changed
- Tighter Fediverse Interactions box: less padding, a smaller heading and smaller gaps
- Tighter Webmention Likes/Reposts lists: smaller heading, no list indent, 40px avatars
- Tighter comment form: removed the paragraph margin that doubled the gap between fields, smaller "Leave a Comment" heading, and a 5-row comment box instead of 8

## [1.1.8] - 2026-12-07

### Changed
- Tighter spacing at the end of single posts: less space around the author bio, a slightly smaller bio box, and a smaller gap between the post and the Fediverse interactions

## [1.1.7] - 2026-12-07

### Added
- Blockquote and pullquote styling, with print and dark-mode rules (synced from the live site)
- Webmention support for Jetpack Social Notes (synced from the live site)

### Changed
- On single posts, the author bio now appears directly after the post content, followed by Jetpack Related Posts, then categories and tags. Related Posts are no longer appended to the content; `cornerstone_related_posts()` prints them instead

## [1.1.6] - 2026-08-19

### Removed
- Theme's built-in Related Posts section (`single.php`, `cornerstone_get_related_posts()`) to avoid duplicating WordPress Core's native related posts feature when both are active

## [1.1.5] - 2026-07-02

### Fixed
- Featured image captions on Pages (e.g. `page.php`) now display on the front end; the caption output logic present in `index.php` and `single.php` was missing from `page.php`

## [1.1.4] - 2026-07-02

### Fixed
- Hardened output escaping across theme templates: site tagline (`header.php`), related post/post navigation links and titles, category/tag links and names (`single.php`), and comment date attribute (`comments.php`)
- Added Subresource Integrity (SRI) hash to the Font Awesome CDN stylesheet to protect against a compromised or tampered CDN response

## [1.1.3] - 2026-07-02

### Reverted
- Removed `activitypub_object_content_template` filter introduced in 1.1.2; it did not fix Social Note duplication and caused all federation to be delayed; correct approach for ActivityPub v9.x is still under investigation

## [1.1.2] - 2026-07-02

### Fixed
- Jetpack Social Notes no longer duplicate their text on Mastodon; the hidden title string is no longer prepended to the ActivityPub payload

### Changed
- `activitypub_object_content_template` filter scoped to `sn` post type only — standard posts, pages, and all other content types are unaffected

## [1.1.1] - 2026-05-20

### Fixed
- Release zip no longer includes absolute paths from the build machine (fixes broken installation reported in #5)
- Automated release packaging via GitHub Actions to prevent recurrence

### Changed
- `comments.php`: replaced `htmlspecialchars()` with `esc_url()` for comment permalink output
- `functions.php`: fixed mixed tab/space indentation; removed imprecise `.social` Mastodon catch-all
- `functions.php`: ActivityPub reactions now cached with transients to avoid per-request database queries
- `header.php`: h-card author lookup now uses WordPress admin email instead of hardcoded username

## [1.1.0] - 2025-12-27

### Added
- New `cornerstone_get_activitypub_avatar()` helper function to retrieve Fediverse avatars
- Support for ActivityPub plugin's cached actor icons in Fediverse Interactions section

### Fixed
- Fediverse Interactions now display actual Fediverse avatars instead of Gravatar fallbacks
- Avatars now properly show the user's Fediverse profile picture from Mastodon, Pixelfed, etc.

### Changed
- Fediverse reactions section now uses direct `<img>` tags with lazy loading for better performance
- Avatar images include proper `width`, `height`, and `loading="lazy"` attributes
- Improved fallback chain: ActivityPub actor icon → avatar_url meta → Webmention avatar → WordPress get_avatar_url → Gravatar

### Technical
- The avatar helper checks multiple comment meta keys: `activitypub_actor_icon`, `avatar_url`, `activitypub_actor`, `semantic_linkbacks_avatar`
- Uses WordPress `get_avatar_url()` with comment object to allow ActivityPub plugin filters to work
- Graceful fallback to Gravatar with mystery person default if no Fediverse avatar found

## [1.0.9] - 2025-12-26

### Added
- Dark mode styles for post navigation
- Dark mode styles for social icons
- Dark mode styles for related post cards

### Fixed
- Removed duplicate CSS declarations in dark mode section
- Fixed duplicate `rel` attribute on social icon links
- Dynamic version string for stylesheet cache busting

### Removed
- Backup files (.bak, .old, .new) from theme directory

## [1.0.8] - 2025-12-26

### Added
- Table styling with visible borders for both standard and dark modes
- Alternating row colours for improved table readability
- Hover effects on table rows for better visual feedback
- Proper padding and spacing for table cells and headers

### Fixed
- Tables now display visible borders in both light and dark colour schemes
- Improved table contrast and readability across all colour modes

## [1.0.7] - 2025-11-21

## Added
- Social media icons in author bio section (displays as circular icon buttons instead of raw URLs)
- Automatic platform detection for 23+ social platforms (Mastodon, Bluesky, Twitter/X, LinkedIn, Instagram, GitHub, YouTube, and more)
- Support for Mastodon instances and fediverse platforms

## Changed
- Upgraded Font Awesome from 6.4.0 to 6.6.0 for Bluesky icon support
- Author bio social links now render as styled icon buttons with hover effects
- Added dark mode support for social icon styling

## Technical
- Added `cornerstone_get_social_platform()` function to detect social platforms from URLs
- Added `cornerstone_get_social_icon()` function to return Font Awesome icon classes
- Updated `single.php` to use helper functions for icon rendering
- Enhanced CSS with `.social-icon` and `.author-social` styling

## [1.0.6] - 2025-10-16

### Added
- Native featured image caption support (removes dependency on FSM Custom Featured Image Caption plugin)
- HTML formatting support in featured image captions

### Changed
- Increased base font size from 16px to 18px for improved readability
- Consolidated duplicate dark mode CSS blocks

### Fixed
- Dark mode contrast issues in navigation menu (mobile and desktop)
- Dark mode contrast for dropdown sub-menus
- Author bio text and name link visibility in dark mode
- Related Posts heading visibility in dark mode
- Fediverse Reactions now only display on single post pages
- Comment form now works properly using WordPress native functionality

### Credits
- Special thanks to Daniel Brinneman for reporting accessibility and display issues

## [1.0.5] - [previous date]

Update CHANGELOG for version 1.0.6

## [1.0.0] - 2025-10-02

### Added
- Initial release
- Full microformats2 support (h-card, h-entry)
- Representative h-card with author information
- ActivityPub likes and boosts display
- Webmentions integration
- Responsive mobile-first design
- Dark mode support
- Accessibility features
- Translation ready
- Footer widget areas
- Custom logo and header support
- Threaded comments
- Sticky posts
- Featured images
- Print styles
- Custom menus
