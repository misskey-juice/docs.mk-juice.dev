# Channel federation

A feature that lets posts in a channel be delivered to other servers too. In standard Misskey, posts in channels are not delivered to other servers.

## How to use

If you set a "Federation hashtag" on the channel's edit screen, posts in that channel are also delivered publicly to other servers.

- Only alphanumeric characters and `_` can be used, up to 50 characters.
- The hashtag `#juice_channel_<the text you set>` is added to the end of the post's text.
- If you leave it empty, the channel is not federated, as before.
- The page of a federated channel shows that its posts are also delivered to other servers.

## Not federating a single post

If you choose "Defederate" in the post form, that post is not delivered to other servers.

## Posts that are not federated

The following posts are not federated, even in a channel where a hashtag has been set.

- Posts by people who cannot post publicly
- Posts that contain sensitive words
- Replies to and renotes of posts that are not federated (such as posts made before the hashtag was set)

Posts in a sensitive channel are delivered as sensitive posts.

## Replies and renotes from other servers

- Replies from other servers do not go into the channel (they are shown in the thread).
- For posts in a channel that does not allow renotes outside the channel, renotes (boosts) made on other servers are not taken in.

## For server admins

The prefix put before the hashtag (`juice_channel_` by default) can be changed under "Channel federation" in "JUICE" in the control panel.

- Only alphanumeric characters and `_` can be used, up to 50 characters. If you leave it empty, the hashtag is just the text set in the channel.
- Changing it changes the hashtag added to posts from then on (earlier posts stay as they are).
