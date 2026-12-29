# JUICE feature settings

Juice Server has several original features not found in standard Misskey. Settings for these original features are grouped together under the **"JUICE" item** in the control panel, organized into three categories: "Account", "Timeline & display", and "Request forms".

## Main items you can configure

After logging in with an admin account, go to Control Panel → "JUICE" to change the following kinds of settings — enabling/disabling original features and various options:

- Enable/disable each [social login](./social-login.md) provider (Discord, Google, GitHub, GitLab, Microsoft), and set its client ID, client secret, and the shared redirect URI
- Enable/disable [approval-based signup](./approval-signup.md), whether a registration reason is required, and its maximum character count
- "Follow approval for new accounts (default)": the period used when a user chooses "Use default" for "Require approval for follows from new accounts" in Settings → Privacy. It can be set separately for follows from local users and from remote users, and can also be turned off (for remote accounts, the period counts from when this server first learned about the account). Follows from recently created accounts are held as follow requests. If a user sets their own period or turns it off, their setting takes priority. The user's "Use default" option shows the current default (e.g. "Use default (currently 1 day(s))")
- The aggregation period and number of users shown for [user ranking](./user-ranking.md)
- Enable/disable the [relay timeline](./relay-timeline.md)
- Enable/disable the [media timeline](./media-timeline.md)
- The maximum file size the [MIDI player](./midi-player.md) will play back (default 500KB), and the piano roll visualizer's enabled state, roll speed, and max polyphony
- Enable/disable [emoji requests](./emoji-request.md) and avatar decoration requests, the limit on simultaneous requests, the daily submission limit, and which fields (category, tags, license, description) are required
- Enable/disable [LaTeX (math) rendering](./latex.md)
- Enable/disable the [contact form](./contact-form.md), manage its categories, and set the maximum body length
- Enable/disable [drawing chat](./draw-room.md), and the max stroke data per room
- Show avatar decorations of users on Misskey-based servers (Misskey, CherryPick, Sharkey) (enabled by default)
- Manage [abuse report](./abuse-report.md) categories
- Reject email addresses with a +tag (`name+tag@…`) or Gmail addresses containing dots (`na.me@gmail.com`) for new signups and email address changes. Disabled by default; +tags and Gmail dots can be toggled independently. It applies regardless of whether a matching account already exists, and the signup screen shows the reason. The contact form is not affected
- A setting to block disposable email addresses (disabled by default). Addresses whose domain (or a parent domain) is on the [disposable-email-domains](https://github.com/disposable-email-domains/disposable-email-domains) list are rejected for sign-up, email address changes, and the contact form (when the reply method is email). This works regardless of the "email address validation" method. The list is refreshed once a day; if it cannot be fetched, the previous list stays in use (nothing is rejected by this list until it has been fetched once). The admin screen shows the current number of domains and when the list was fetched. Domains listed by mistake are accepted if you add them, one per line, to "Domains never treated as disposable"
- [Import approval](./import-approval.md): which import types require approval (by default only following; muting, blocking, lists, and antennas can also be chosen)
- Show/hide the "Register with invitation code" button on the welcome page / "Add account" menu, and the "Explore other servers" button
- The custom splash text shown on the loading screen at startup
- The prefix put before federation hashtags in [channel federation](./channel-federation.md) (default `juice_channel_`)
- Tags to add to the `<head>` of every page ("Page `<head>`"). They can be used for site ownership verification, OGP, `rel="me"`, and so on (up to 8192 characters). Only `<meta>` and `<link>` tags are applied; other tags (such as `<script>`) are ignored. `<link>` tags are applied only if their `rel` is `me`, `alternate`, `canonical`, `author`, `license`, `pgpkey`, `privacy-policy`, `terms-of-service`, or `help`. On pages that already output a meta tag with the same name, such as note and user pages, the page's own tag takes precedence

Per-user settings (such as [widget position](./widget-position.md), which timelines appear in the timeline tab bar and their order, auto-local-only for posts containing decorative MFM, the search engine used by MFM search boxes, or the favorite and reaction buttons next to a note's "+" button, the setting to not nyaize cat posts, the setting to [piggyback on reactions with remote emojis](./reaction-enhancements.md#piggybacking-on-reactions), the setting to [disable downloads of attached novel .txt files from the start](./novel.md#preventing-downloads-of-attached-txt-files), or the [mascot](./mascot.md)) are changed separately, from `/settings/juice`.

For details on each feature, see its respective page.
