# JUICE Wrapped (a year in review)

A feature that lets you look back on the notes you posted, your reactions, and more from the past year in slides. Your year is squeezed into a glass of juice, with a flavor such as "Midnight Orange". It is based on [Spotify Wrapped](https://www.spotify.com/wrapped/).

Only you can see yours. You can't see anyone else's, and there is no screen for server admins to view it either.

## How to open it

Each year's recap becomes available in December. The first one is for 2026.

- From December 25 to January 31, a notice appears above the timeline. If you close it with "×", it won't appear again for that year.
- In December and January, "JUICE Wrapped" appears under "More!" in the menu.
- At other times, you can open it by adding the year to the address, as in `/juice-wrapped/2026`.

Before the year is over, the numbers are only the count so far. Open it again after the year ends to see the full year.

## Turning the slides

- Press the card to go to the next slide. Press near its left side to go back.
- On smartphones and tablets, you can also swipe sideways.
- On a keyboard, use the left and right arrow keys.

## What you'll see

- The number of notes (original notes, replies, quotes, renotes) and how many characters you wrote
- A calendar of the days you posted, your longest streak, your busiest day, and the days you logged in
- The hours and days of the week you posted most
- The reactions you received, and who sent you the most
- The reactions you sent, and who you sent the most
- Your most reacted notes
- Who you talked with most
- The hashtags, custom emoji, and channels you used most
- The flavor of your year and what's in the juice
- A summary image

Slides with nothing to look back on are skipped.

## The summary image

The last slide shows an image that sums up your year.

- "Attach to a note" puts the image in your Drive and opens the post form with the image and the hashtag `#JuiceWrapped2026`. Whether to post it, and with what visibility, is up to you in the post form.
- "Save image" saves it to your device.
- In browsers that support it, you can also send it to other apps with "Share".

The image contains your name, ID, and icon, the server's name and address, the flavor of your year, the numbers of notes and reactions, and the emoji of the reactions you received. It does not contain other people's names or the contents of your notes.

## How things are counted

- Days and hours follow the time zone of the device you're viewing on.
- Deleted notes are not included.
- Notes with "Direct" visibility are counted, but they don't appear in "Your most reacted notes".
- "Who you talked with most" is based on the number of replies, renotes, and reactions, with replies weighing the most. People with whom reactions only went one way don't appear.
- People you have muted or blocked, and suspended accounts, don't appear.
- The "juice" percentage is the share of your notes that are not renotes.

## For server admins

You can turn it on or off with "JUICE Wrapped" under "Features" in the [JUICE settings](./settings.md) of the control panel (it is on by default). When it is off, the notice and the menu item don't appear either.

The numbers are counted when a user opens the page, and only for that user. The result is kept in Redis and reused for one hour while the year is still going, and for one day after it ends.
