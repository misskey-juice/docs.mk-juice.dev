# "Mutuals only" visibility

A visibility setting that makes a post visible only to people you mutually follow at the time of posting. If you follow each other, people on other servers receive it too. It is based on a feature of [Fedibird](https://github.com/fedibird/mastodon).

## How to use

Choose "Mutuals only" from the visibility button in the post form. It also works with quotes, drafts, and scheduled posts.

- A scheduled post is delivered to the people you mutually follow at the time it is posted.
- If "Remember note visibility settings" is turned on in settings, "Mutuals only" is remembered as well. The remembered visibility is also used for renotes made without opening the post form.

## Who receives it

- People you mutually follow at the time of posting
- People you mention in the text, and the person you are replying to (even if you don't follow each other)

For the people you mutually follow, the post appears in their home timeline. People who become mutual followers later cannot see it. People who stop being mutual followers after you posted can still see it.

## Notifications

The people you mutually follow are not notified. The post does not appear under "Mentions" or "Direct notes" on their notifications page either.

People you mention in the text and the person you are replying to are notified as usual.

## The list of recipients

The list of who received the post is not shown on any screen or returned by the API, not even to the person who posted it. It is included only in the file you get when you export your own notes.

::: info Note
- Reactions to the post, for example, may show that other people received it too.
- As with ordinary direct posts, the server's staff may be able to check the recipients in the delivery records.
:::

## When it is delivered to people on other servers

Other servers receive it as a "Direct" post, so it behaves differently from this server.

- On the other server, people are notified in the same way as for an ordinary direct post.
- People on the same server who received it may be able to see each other in the list of recipients. People on different servers are not included in that list.
- Renotes without a quote, and reactions added by people on this server, are not sent to other servers.

## When it cannot be used

- When you have more than 1000 mutual followers
- When posting to a channel
- When replying to a "Direct" post (it can be chosen for replies to "Mutuals only" posts)

## Replying to a "Mutuals only" post

- Replies to your own post start as "Mutuals only".
- Replies to someone else's post start as "Direct", delivered only to the person who posted it.

## For developers

- Added `isMutualOnly` to `notes/create`, `notes/drafts/create`, and `notes/drafts/update`. When it is `true`, the post is made as "Mutuals only" regardless of the values of `visibility` and `visibleUserIds`. It is ignored when posting to a channel.
- `isMutualOnly` is set on "Mutuals only" notes. Their `visibility` is `specified`, and `visibleUserIds` only shows whether the person viewing the note is one of the recipients.
- If you have more than 1000 mutual followers, `notes/create` returns `TOO_MANY_MUTUAL_FOLLOWERS`.
