<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/readme/hero-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.webp">
  <img src="assets/readme/hero-light.webp" width="1620" alt="Dusty: a Mac app to dig for music on YouTube Music, YouTube and Bandcamp">
</picture>

# Dusty

Dusty is a native Mac app for people who dig for music. Play YouTube Music, YouTube and Bandcamp in one place, hear your whole wishlist, keep your finds in crates and search with DIGGER, an AI that digs with you.

**[Download Dusty for Mac](https://dusty.agentik-os.com/download)** · [All releases](https://github.com/agentik-os/dusty-releases/releases) · [Website](https://dusty.agentik-os.com/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/dusty-dark.png">
  <img src="images/dusty-light.png" alt="Dusty for Mac: twelve saved records with their covers, the source rail and the player bar" width="800">
</picture>

*Real app, sample library.*

## Overview

- **[Play all](https://dusty.agentik-os.com/features/play-all).** Queue your whole Bandcamp wishlist, a fan's collection, a label or a YouTube channel with one button. Up to 200 releases per run on Bandcamp.
- **[DIGGER, the AI](https://dusty.agentik-os.com/features/digger-ai).** Ask for records close to the one playing. It searches real catalogs and says why each one fits. It runs on your Claude Code or Codex subscription, or on a free local model with Ollama. It never buys or posts.
- **[For you](https://dusty.agentik-os.com/features/music-recommendations).** Suggestions built from the records you own, each with its reason.
- **[Next nights](https://dusty.agentik-os.com/features/concerts-and-scenes).** Concerts and club nights near you with the artists you listen to.
- **[Finds, crates and vinyl](https://dusty.agentik-os.com/features/finds-crates-vinyl).** Notes, crates, pressings from Discogs and where to buy.
- **[Player](#player).** Queue, equalizer, mini player and a full screen for each source.
- **[Your Mac](#on-your-mac).** Widget, media keys, Shortcuts, AppleScript and a [terminal command](#terminal-and-agent-tools).

## Every feature

402 features in 22 areas.

### Sources and navigation

Three music sources in one window, and the sidebar, pages and panels around them.

<details>
<summary>Sources and navigation, 32 features</summary>

- **Three sources**: YouTube Music, YouTube and Bandcamp in one window, each with its own pages.
- **One source at a time**: Start one source and Dusty pauses the others, so two tracks never play over each other.
- **Resume the right source**: After an interruption, Play continues the source that was playing, not another one.
- **Choose visible sources**: Show Music, Video and Bandcamp, or hide the ones you do not use. One always stays on.
- **Next source**: Step to the next source from the View menu or the keyboard.
- **Icons only in the source switcher**: Show the sources without their names.
- **Browser-style tabs in the sidebar**: Listen, Digging, Library and DIGGER each have a tab.
- **Collapsible sidebar groups**: Fold a group; Dusty remembers it for each source.
- **Find in the sidebar**: Filter the rows, or send the words on as a search.
- **Hide the sidebar**: From the toolbar, the View menu or the keyboard.
- **Source rail menu**: Settings, Appearance, Account and sync, Keyboard Shortcuts, visible sources and Bandcamp downloads from one button.
- **Back**: Closes Settings, goes back a page, then through the sidebar history.
- **Swipe back**: Swipe right on the trackpad to go back a page.
- **Pull to refresh**: Pull a feed down to load it again.
- **Refresh a page**: A Refresh button on Home, Library, History, Community, Influence and Next nights.
- **Pages that keep loading**: Lists load their next page as you reach the end, with Retry when one fails.
- **Retry with a reason**: A page that fails says why and offers Retry.
- **Grid or rows**: Switch a collection between covers and compact rows.
- **Side panel**: One panel with Up next, Lyrics and DIGGER tabs.
- **Side panel in a small window**: The panel opens over the page. Escape or a click outside closes it.
- **Play button on every cover**: Point at a cover and play it without opening the page.
- **Heart on every cover**: Like a record, a playlist or a video from its cover.
- **Saved views**: Save the filters of For you, Influence, Discover, Finds or the Watch list under a name, then rename or delete it.
- **Filters popover**: One place for the filters and the sort order of a page, with a mark when a filter is on.
- **Status bar**: Shows background work, a pinned record and the search hint. `Behind a setting`
- **Pause digging**: Stop and resume the background digging from the status bar.
- **Search hint**: Show or hide the reminder of the search shortcut.
- **Item menu**: Right-click a track, album, release, video, artist or label for the same set of actions. The More button opens the same menu.
- **Copy link, Share and Open in browser**: Send the item on, or open its original page.
- **Search elsewhere in Dusty**: Right-click a track to look for it on Bandcamp, YouTube or YouTube Music.
- **Undo toast**: Undo a like, a hidden pick, a removed find or a playlist change for a few seconds.
- **Closing keeps the music**: Close the window and playback goes on. Click the Dock icon to come back.

</details>

### Search and the command panel

Search one source, all of them, or your own finds, and run commands from the same field.

- **Command panel**: Search, open a page, run a command or ask DIGGER from one field.
- **Search scopes**: Everything, YouTube Music, YouTube, Bandcamp, Digging or Ask DIGGER.
- **Results from every catalog**: Open a match straight from its source.
- **Best match first**: Type "play" and a name, an artist or a label, and the best match is on top.
- **Questions go to DIGGER**: A question typed in the panel is offered to DIGGER.
- **Commands in words**: On YouTube Music, say what you want, such as shuffle or play something calm. Needs an AI provider. `macOS 26 or later`
- **Clear recent searches**: Per scope.
- **YouTube Music search**: Suggestions as you type, and keyboard control of the list.
- **YouTube Music result filters**: Songs, videos, albums, artists, profiles, featured and community playlists, podcasts and episodes.
- **YouTube search**: All, videos, channels or playlists.
- **YouTube search history**: See recent searches, remove one, clear all or manage them.
- **Bandcamp search**: Music or fans.

### YouTube Music

Your YouTube Music account with its library, radio, podcasts and lyrics.

- **Home**: Your personal shelves, with arrows, wheel scrolling and Play all on a shelf.
- **Favorites**: Pin songs, albums, playlists and artists to Home and drag them into your order.
- **Explore**: New music and featured shelves.
- **Charts**: Current charts, with Play and Shuffle for the top songs.
- **Moods and genres**: Browse by feeling or by style.
- **New releases**: The latest albums and singles.
- **Podcasts**: Shows and episodes, with Play latest, Subscribe and played marks. Shown where YouTube Music offers podcasts.
- **Library**: Playlists, albums, uploads, artists and podcasts, together or filtered.
- **Liked music**: Every song you liked.
- **History**: What you played, day by day.
- **Artist pages**: Top songs, albums, singles and EPs, videos, playlists, episodes, podcasts and related artists.
- **Shuffle or mix an artist**: Shuffle the songs or start the artist's mix.
- **Subscribe to an artist**: From the artist page or the widget.
- **Open an artist's scene**: Go from the artist to nights and neighbours.
- **Album and playlist pages**: Play, Shuffle, Play next, Add to queue, Like, Want and Add to library.
- **Play next and Add to queue**: For a song, an album, an episode or a podcast.
- **Radio from any song**: Similar music follows the track you picked.
- **Like, dislike and library**: Rate a song or save it to the library.
- **Go to artist or album**: From any song.
- **Synced lyrics**: Lines follow the song. Click a line to jump there.
- **Lyrics in Latin letters**: Romanizes Japanese, Korean and Cyrillic lyrics. You can turn it off.
- **Explain lyrics**: Ask what a song is about. Needs an AI provider.
- **Music video window**: Watch the video of a song in a floating window that snaps to the nearest corner.
- **Audio quality**: Auto, Low, Normal or High.
- **Guest mode**: Browse and play public music without a Google account.

### Playlists

Managed in the same way in the sidebar, the library and on the playlist page.

- **New playlist**: Name, description and privacy: public, unlisted or private.
- **Rename and edit details**: On playlists your account made.
- **Change privacy**: Dusty asks before it makes a playlist public.
- **Duplicate**: Copy your playlist, or save a copy of someone else's.
- **Delete with Undo**: Dusty asks first, then waits a few seconds before it deletes anything.
- **Add a song to a playlist**: From any song menu, or into a new playlist.
- **Remove a song**: From the track row.
- **Sort playlists**: Recent, A to Z or your own order.
- **Drag into your order**: In the sidebar or on the page. The order stays on this Mac and changes nothing on the service.
- **Undo a reorder**: Command-Z puts the old order back.
- **Pin to the sidebar**: Keep playlists, albums and artists at the top, in your order.
- **Share a playlist**: Copy the link, open it in the browser or use the share sheet.
- **Open a playlist from the sidebar**: For YouTube Music and YouTube.
- **Refine a playlist with AI**: Ask for changes in words, see the suggestions, then apply them. Needs an AI provider.
- **Save the queue as a playlist**: From the queue panel.

### YouTube

Your YouTube account in a native window, with whole lists that play one after another.

<details>
<summary>YouTube, 35 features</summary>

- **Home**: Your recommendations, with topics.
- **Explore**: Gaming, news, sports, live, fashion and learning.
- **Shorts**: Scroll from one Short to the next.
- **Move to the next Short**: When the current one ends. You can turn it off.
- **Subscriptions**: New videos by day, with a row of your channels.
- **Every channel you follow**: One list you can search, sort five ways and limit to channels with new videos today.
- **Channel quick actions**: Open, play the latest video, copy the link or open on YouTube.
- **Subscribe and unsubscribe**: With a confirmation and Undo.
- **Play all**: On Home, a Home shelf, Explore, Search, History, Subscriptions, one day of subscriptions, a channel, a playlist and related videos.
- **Shuffle a list**: Covers the whole list, also the pages that are not loaded yet.
- **Stop the list**: Keep the video and drop what follows.
- **Continue with the list**: Click one video and the rest of the list follows.
- **Up next**: See what comes and jump ahead.
- **Channel pages**: Videos, Shorts, Live and similar channels.
- **Sort a channel**: By release date, views, likes or title, in both directions.
- **Watch page**: Video, description, related videos, chapters and comments in one place.
- **Links and timestamps in the description**: A timestamp seeks. YouTube and Bandcamp links open inside Dusty.
- **Chapters**: Read from YouTube, or from timestamps in the description. Search the list and jump.
- **Chapter in the player**: The current chapter by name, a mark for each chapter on the timeline, and previous and next.
- **Collaborators**: See every channel of a shared video and subscribe to each one.
- **Comments**: Read, like, dislike, write and reply. Open an author's channel.
- **Like, dislike and Watch Later**: From the watch page or the player.
- **Not interested**: Tell YouTube to stop recommending a video or a channel, with Undo.
- **Watch Later, Liked, History and Playlists**: Your YouTube lists.
- **Captions**: Pick a caption track.
- **Speed**: Change the playback speed.
- **Video quality and audio track**: Choose both from the player.
- **Skip 30 seconds**: Back or forward.
- **Controls on the video**: They appear when you move the pointer. `Behind a setting`
- **Floating video**: Take the video out into its own window and put it back.
- **Float on top**: Keep that window above the others. `Behind a setting`
- **Pop out when you leave**: Leave the page and the video keeps playing in a small window. You can turn it off.
- **Full view**: Fill the screen with the button, the keyboard or a double-click on the video.
- **YouTube's own autoplay stays off**: Dusty decides what comes next.
- **Scroll over the video**: The page scrolls when the pointer is on the video.

</details>

### Bandcamp

Your collection and wishlist, plus the shop fronts, artists, labels and fans of Bandcamp.

- **Purchases and Wishlist**: Your whole collection with a filter.
- **Following**: The artists and labels you follow, and the fans.
- **Play all**: The first release starts at once and the rest join while you listen, up to 200 releases a run.
- **Five orders**: Newest, oldest, A to Z, Z to A or shuffled.
- **Vinyl only**: Play only the releases sold on vinyl.
- **Cancel while it loads**: What is already in the queue stays.
- **Discover**: Browse by tag, format and Top or New.
- **Tag suggestions**: Popular tags while you type, ten quick tags and keyboard control.
- **Front page**: Bandcamp's own front page and its Daily articles.
- **Vinyl**: Releases sold on vinyl.
- **Tags**: Save tags and open them again. Dusty suggests tags from your purchases and wishlist.
- **Album pages**: Tracks, tags, formats, prices, credits and what fans say.
- **Buy on Bandcamp**: Opens the shop page for the release or for one format. You pay there.
- **Similar releases**: Recommended records, similar artists and labels, and fans who bought it.
- **Artist and label pages**: The catalog with filters and sort, and the artists on a label.
- **Follow an artist or label**: From its page.
- **Add to wishlist**: From the album, the player or a cover.
- **Fan pages**: See and play what someone with your taste bought.
- **Community**: The latest purchases and wishlist adds of the fans you follow, sorted by fans, date or title.
- **Download a purchase**: FLAC, WAV, AIFF, ALAC, MP3 320, MP3 V0, AAC or Ogg Vorbis, then Show in Finder.
- **Physical format mark**: See on the cover that a record exists on vinyl, CD or cassette.
- **Fast start**: The next track is prepared in advance and stream addresses are kept until they expire.
- **More than one Bandcamp account**: Add accounts and switch between them.
- **Heard marks**: Dusty notes the releases you have listened to, to keep new ones apart.

### For you and Influence

Suggestions that start from the records you own and the people you follow.

- **Picks with a reason**: Each suggestion says why it is there.
- **Four ways to dig**: Mix, Deepen, Back in time and Detour.
- **Choose the starting point**: Your purchases, your wishlist, who you follow or one record.
- **Dig from a pick**: Make it the new starting record, and go back when you want.
- **Top pick**: Play it, open it, like it, want it, add it to a crate or find where to buy it.
- **Not interested**: Hides the pick, with Undo.
- **Shuffle the picks**: See another selection.
- **Show and hide**: Vinyl only, new names only, what you own, your wishlist, what you heard and fan comments.
- **Play all picks**: In the order on the page.
- **New picks notice**: Fresh picks wait behind a banner, so the page never changes while you read it.
- **Influence**: New releases from the artists and labels you follow.
- **Filter Influence**: By format, period, artists or labels, tag, and unheard releases.
- **Mark as heard**: One release or all of them, with Undo.
- **Who to follow next**: Artists and labels close to yours, with a preview and the sources behind it.

### Finds

A memory for the tracks, records, mix moments, artists and labels you want to keep.

- **Save to Finds**: From any item, with where and when you heard it.
- **Save and edit**: Save and open a small sheet for the version, your reason, uses, a date and crates.
- **Inbox**: New finds wait until you keep them, listen again or pass. The sidebar shows how many.
- **Finds views**: To relisten, Due, Kept, Wanted, Owned, Liked, Passed and All.
- **Finds table**: Sort by title, artist, status, rating, use, tempo, key, date added or last heard.
- **Search and filter finds**: By words, source, use, crate or label.
- **Change many finds at once**: Select rows and set the verdict, want, owned, crate, export or delete.
- **Find details**: A panel with everything about one find.
- **Why you like it**: Write your reason. DIGGER sees it only if you allow it.
- **Rating, tags, tempo and key**: Add them by hand.
- **Uses**: Opening, build, tension, peak, breather, closing, home listening or reference.
- **Where you heard it**: The mix and the minute. Play from that moment again.
- **Label of a find**: Write the label and see everything you kept on it.
- **A date to listen again**: Tomorrow, next week, in some days, before a gig or a date you pick.
- **Buying notes**: Formats, maximum price, condition, stores, a note and saved offers. Mark it as owned.
- **Links on a find**: Play it, or open it on Bandcamp, YouTube, Discogs or Where to buy.
- **Dig from a find**: Look for music near this record with one key.
- **Import and export finds**: JSON or CSV out, JSON in.
- **Backup check**: If the file is damaged, Dusty says so and offers to restore a copy or show it in Finder.
- **One heart everywhere**: The player bars, the full screen, the mini player, the widget, the Dock, AppleScript and the command panel all like on the service that plays and save to Finds.
- **Want**: Mark a record to buy, apart from a like.

### Crates

Group finds for a set, a mood or a date.

- **New crate**: With a name and a purpose.
- **Add to crate**: From any item, the player or the details of a find.
- **Play a crate**: In its order, across the three sources.
- **Order a crate**: Drag the entries and give each one a role.
- **Budget**: Set an amount and a price for each entry, and see what is left.
- **Gig date**: Give the crate a date.
- **Rename, describe, duplicate and archive**: From the card, the row or the page.
- **Share or export a crate**: As text, in the share sheet, as CSV or as JSON.
- **Sort crates**: Recent, A to Z or your own order by dragging.
- **Suggestions for a crate**: Accept or dismiss what DIGGER proposes.

### Mixes and tracklists

Find the track inside a long set.

- **Tracklist of a mix**: Read from the chapters, the description or a comment, with the source named.
- **Jump to a track in a mix**: From the watch page or the mix menu in the YouTube Music player.
- **Save the track that plays**: A find made during a mix keeps the track and the minute.
- **Buy the track that plays**: Where to buy follows the track in the mix, and not the mix title.

### Vinyl and shops

Find the pressing, the price and the shop. Dusty never buys.

- **Where to buy**: Pressings, record shops, second-hand sites and digital stores for one track or record.
- **Discogs pressings**: See each pressing and the copies for sale.
- **Eight record shops**: Juno Records, Deejay.de, HHV, Decks, Hard Wax, Phonica, Rush Hour and Clone.
- **Digital stores**: Bandcamp, Beatport, Juno Download and Traxsource.
- **Second-hand search**: Ready-made searches for Wallapop, Milanuncios, Vinted, Leboncoin, Kleinanzeigen, Marktplaats and Subito, opened in your browser.
- **Second-hand words**: Search by catalogue number, label, format and language, or fill them in from a pressing.
- **Seven countries**: Spain, France, the United Kingdom, Germany, Italy, the Netherlands and Portugal. Choose the countries and the sites.
- **Saved second-hand searches**: With a maximum price, notes and the listings you paste.
- **Discogs price guide**: Lowest price, copies for sale and suggested prices for a pressing. Needs a Discogs token. `Behind a setting`
- **Which record?** Checks which release carries the version you hear, and says how sure it is and why.
- **Compare pressings**: See what tells two pressings apart: the label, the number, the runout, the country or the year.
- **Pin a record**: Keep the right record with the track.
- **Versions page**: Your pinned records and the finds that still need a check.
- **Discogs wantlist**: Add a record from Dusty. Want can add it by itself. `Behind a setting`
- **Watch list**: New vinyl and represses from the labels and artists you choose.
- **Currency**: EUR, GBP, USD, CAD, AUD, JPY or CHF.

### Nights and scenes

Concerts and club nights for the artists you listen to, and the links between them.

- **Next nights**: Dates for the artists, labels, venues and promoters you follow.
- **Your places**: Add home cities and set how far you would travel and how far ahead to look.
- **Trip**: Give a city and two dates to see what is on while you are there.
- **Hide headliners who play everywhere**: Keeps the list to dates that say something about your taste. You can turn it off.
- **Confirm the artist**: When two artists share a name, say which one is yours.
- **Calendar out**: Add a night to Calendar, or save the list as an .ics file.
- **Calendar in**: Import the nights you saved from an .ics file.
- **Tickets**: Opens the event page, or a ticket search on Resident Advisor, Shotgun or Dice.
- **Event pages**: Line-up by day and stage, venue and promoter.
- **Scenes search**: Artists, labels, clubs and promoters.
- **Artist scene page**: Past and upcoming nights, filtered by clubs, festivals, B2B or live.
- **Played with**: A list or a graph of the artists who share nights, with the nights behind each link.
- **Follow venues, promoters and labels**: Their nights reach your list.
- **Similar artists and labels**: With the reasons, marked as documented or estimated.
- **Shows on Bandcamp pages**: Reads the dates artists publish there.
- **Resident Advisor listings**: Slow, cached, read-only lookups. Resident Advisor does not allow automated access, so Dusty shows its terms before you turn it on. `Behind a setting`
- **Shotgun for organisers**: Connect your organiser account with its own token to see its nights. `Behind a setting`
- **MusicBrainz, Discogs and Bandcamp as sources**: Turn each one on or off for the links between artists, labels and nights.
- **Clear the scene cache**: All of it, or all but the artists you confirmed.

### DIGGER, the AI

An agent that searches real catalogs, plays what it finds and works with your finds and playlists. It never buys.

<details>
<summary>DIGGER, the AI, 43 features</summary>

- **DIGGER panel**: Chat beside the page. Resize it, or keep it as a tab.
- **It sees the page you are on**: Ask about this label or this record without its name. Open the list to see what it can read.
- **Starters**: Questions that fit the time of day, the track or your scene.
- **Digging brief**: Three ways to go on from the record that plays: close, an unexpected neighbour or a new scene.
- **Questions in one click**: Who is this, what is similar, where to buy it, when they play, or a playlist from it.
- **Recommendation cards**: Play, queue, save, want or keep a record from the answer, or say why it is not for you.
- **Cards you can play**: Albums, tracks and playlists in the answer play and shuffle there, with their tracklist.
- **See its research**: Open each step to read what it looked up.
- **Edit, retry, copy and share**: For your questions and its answers. Copy a code block on its own.
- **Stop, queue or send now**: Write the next question while it answers.
- **Help when an engine fails**: One button to fix, retry or continue.
- **Chat history**: Search, rename, open and delete old conversations.
- **Research trails**: It can keep the open leads of a search and pick them up later.
- **Playlists on request**: Describe one and DIGGER makes it on YouTube Music, or only in Dusty.
- **Playlist plans**: DIGGER reads the whole library and proposes names, merges, splits, a new order and what to clean up.
- **Nothing moves before you apply**: Tick the steps, apply only the safe ones, pause, resume or undo all.
- **Export a plan**: Save or share it as an HTML page.
- **Likes sorted by genre**: Each track you like joins a playlist for its genre. Playlists you made are never touched. `Behind a setting`
- **Your genres**: Rename, merge, split, pin or exclude a genre, and set how many likes it needs.
- **Tracks to review**: Accept, move or skip the ones it is not sure about.
- **Sort the likes you already have**: See the result first, then apply or discard it. The last batch has Undo.
- **For you today**: A few picks a day from what you play, like, search and follow, each with its reason.
- **Teach it**: More like this, Less like this, Not interested or I already know it.
- **Choose its research**: New releases, similar records, events, sets, second-hand and discovery, once or four times a day.
- **Research when Dusty is closed**: The helper opens Dusty hidden at the time you set, and Dusty closes after it.
- **Notifications with a limit**: Strong matches only, a daily maximum and quiet hours. A recap comes on Sunday.
- **What it learned**: Read it, remove one name or forget everything.
- **Scheduled watch**: Up to eight jobs at the times you set: library changes, followed releases, wishlist, nights, long sets, tracklists, editorial and a weekly digest. `Behind a setting`
- **Digests**: Read, copy as Markdown or answer them in the chat.
- **Proposals**: The watch asks before it changes an account. Approve one, approve all or decline.
- **Pause while Ableton Live runs**: No research or watch during a session.
- **Taste profile**: Scenes, labels, channels, festivals, tempo and what to avoid. Build it from your library, or import and export it as Markdown.
- **Avoid list**: Dusty blocks an artist, a label or a word for every action DIGGER takes.
- **Voice**: Its language, tone and how it addresses you.
- **Daily limits**: It may like, add to the wishlist, follow and edit playlists on its own, up to limits you set. Or it asks each time.
- **Activity log**: Everything it did, with Undo for an hour, Never again and Pause.
- **Accounts it may change**: One YouTube channel, one Bandcamp account, and channels it must never touch.
- **What it may read**: Turn off finds, private notes, taste, plays, likes, playlists, follows, searches or library.
- **Local only**: Keep every digest away from cloud engines, or reword it with a model on the Mac. `Behind a setting`
- **Sound analysis of your files**: Tempo, key and energy for your Bandcamp downloads and the folders you add, measured on the Mac. `Behind a setting`
- **Tracks that sound close**: DIGGER compares your analysed files by tempo, key and energy. `Behind a setting`
- **DIGGER for festivals**: Reads a line-up and marks who you know and who is new.
- **Rebuild a sound**: A guide from published facts and the files you own.

</details>

### AI providers

Pick who answers. The same choice serves DIGGER, the command panel, lyrics and playlist refining.

- **Claude Code**: Uses your Anthropic subscription, limited to Dusty's own tools.
- **Codex**: Uses your ChatGPT subscription, with its shell, web and connectors turned off.
- **Ollama**: A model on your Mac. Pick the one to use.
- **DIGGER Local**: One button downloads a model that fits your Mac's memory, checks it and shows its size. Pause, repair or remove it.
- **Provider status**: See if the provider is ready and what uses it.
- **Turn AI off**: Hides every AI feature.
- **Background helper**: Runs Claude Code and Codex. Install, update, retry or remove it from Settings.
- **Small jobs on the local model**: Ranks, removes duplicates and sums up on the Mac to spare your subscription. `Behind a setting`

### Player

One bar for the source that plays, with a mini player and a full screen.

- **Playback controls**: Play, pause, previous, next and seek.
- **Volume and mute**: From the bar, the menu or the keyboard.
- **Shuffle and repeat**: Shuffle on or off, repeat all or one.
- **Smart Shuffle**: Mixes suggestions into the queue. You set how often, how many and how far ahead, or turn it off.
- **Remember shuffle and repeat**: Keeps both after a restart. `Behind a setting`
- **Queue**: Drag, remove, like or play a row. Remove duplicates, shuffle or clear it.
- **Undo and redo in the queue**: Step back after a change.
- **Waveform on Bandcamp**: See the shape of the track and click to jump.
- **Waveform on YouTube Music**: Measured from Dusty's own sound. macOS asks for your permission first. `Behind a setting`
- **Now playing details**: Click the title for the record, the source and Add to crate.
- **Your own player bar**: Choose the buttons for each source. A hidden one stays in More.
- **Cover size**: Small, medium or large, with the bar.
- **Colour by source**: The player takes the colour of the source that plays. Pick each colour or turn it off.
- **AirPlay**: Send the sound to your speakers.
- **Mini player**: A small window with the controls, seek bar, like, want, lyrics and queue.
- **Mini player on top**: Keep it above other windows. `Behind a setting`
- **Full screen player**: For all three sources, with cover, lyrics and Up next.
- **Three full screen looks**: Now playing, cover only or full info. Keep the controls on screen if you like.
- **Full screen background**: The cover, a picture, a gradient or a colour, with blur, dim, grain and slow movement.
- **Equalizer**: Six bands and a preamp. `Behind a setting`
- **22 equalizer presets**: From Flat and Bass Booster to Spoken Word, plus your own curve.
- **Equalizer status**: Says when macOS still needs your permission or a restart, and has the button for it.
- **Track notifications**: The title and cover when a new track starts. You can turn it off.
- **Restore the last session**: The queue and the position come back at launch.

### On your Mac

Menus, keys, the widget and the ways to automate Dusty.

- **Media keys and Control Center**: Play, pause, skip and scrub whichever source plays.
- **Media keys that skip tracks or seconds**: You choose.
- **Widget**: What is playing, in three sizes, with like, want, subscribe, volume and controls.
- **Dock menu**: Play, next, previous, like and Ask DIGGER.
- **Spotlight**: Find your playlists and albums in Spotlight and play them.
- **Shortcuts actions**: 13 actions: play music, a song, a playlist, an album or your liked music, play or pause, pause, resume, next, previous, current song, like and dislike.
- **AppleScript playback**: Play, pause, skip, volume, shuffle, repeat, mute, like and dislike.
- **AppleScript queue**: Read the queue and the player as JSON, play a video by id, and add or remove tracks.
- **AppleScript for Bandcamp and DIGGER**: Search, play, open, find similar records or vinyl, ask for a wishlist add, or run any DIGGER tool.
- **Links into Dusty**: dusty:// links play a song or open a web link. YouTube links sent to Dusty open there.
- **Open in Dusty for Safari**: Send the video you are watching to Dusty from the toolbar or the right-click menu.
- **WebKit extensions**: Add uBlock Origin Lite, SponsorBlock or another Safari-type extension. None is included.
- **Extension permissions**: Read what an extension asks for before it runs, and again when an update asks for more.
- **Haptic feedback**: On Force Touch trackpads.
- **Several windows, one command**: Command-0 brings the main window back.

### Keyboard

Every shortcut is also in the app, under Help.

<details>
<summary>Keyboard, 26 features</summary>

- **Space**: Play or pause.
- **Command-Right and Command-Left**: Next and previous track.
- **Command-Up and Command-Down**: Volume.
- **Option-Command-Right and Option-Command-Left**: Next and previous chapter.
- **Left and Right on the timeline**: Five seconds back or forward.
- **Command-S and Command-R**: Shuffle and repeat.
- **Command-L**: Lyrics.
- **Command-K, Command-F and Command-J**: Command panel, search and Ask DIGGER.
- **Shift-Command-D**: DIGGER panel.
- **Command-D and Option-Command-D**: Save to Finds, or save and edit.
- **Option-Command-I**: Show the find details.
- **Command-1, Command-2 and Command-3**: Home, Explore and Library.
- **Control-Command or Option-Command with 1, 2 and 3**: YouTube Music, YouTube and Bandcamp.
- **Shift-Command-Y**: Next source.
- **Shift-Command-F and Shift-Command-M**: Full screen player and mini player.
- **Shift-Command-V**: Music video.
- **Shift-Command-R**: Refresh, or shuffle the picks in For you.
- **Command-N**: New playlist, or a new crate on Bandcamp.
- **Command-Comma and Command-Left Bracket**: Open and leave Settings.
- **Command-Slash**: The list of shortcuts.
- **Control-Command-S**: Sidebar.
- **Keys in For you**: Left and Right change the pick, P plays it, D digs from it and X hides it.
- **Keys in Finds**: Return plays, D digs from the record, K keeps it and Delete removes it.
- **Keys in the full screen player**: Q shows Up next, the arrows seek, Space plays and Escape closes.
- **Move rows with the keyboard**: Option-Command with Up or Down moves a playlist or a pin.
- **Arrow keys on sliders**: One step at a time.

</details>

### Terminal and agent tools

dustyctl is a command inside the app. Scripts and AI agents use it to work with the running Dusty.

- **Search and read Bandcamp**: search, release, artist, discover and similar return JSON.
- **Play and open**: play and open take a Bandcamp address.
- **Control playback**: pause, resume, toggle, next and previous.
- **YouTube Music from the terminal**: music-search, music-play and queue.
- **Vinyl from the terminal**: vinyl, versions and where-to-buy.
- **Finds and crates from the terminal**: memory, memory-save and crate-suggest. You accept the crate suggestions in Dusty.
- **Like, wishlist and follow**: like, wishlist-add and follow respect your daily limits and ask you past them.
- **Influence and For you from the terminal**: influence and foryou list the same picks as the app.
- **Scenes from the terminal**: scene-search, scene-artist, scene-label and nights, with a city and dates for a trip.
- **Data jobs on the local model**: chores ranks, removes duplicates, tags or sums up.
- **See the state**: now-playing, page and status say what plays and what is open.
- **74 DIGGER tools**: tools prints them with their schemas and says which ones write. call runs any of them.
- **MCP server**: mcp offers the same tools to an MCP client over standard input and output.
- **Helper from the terminal**: helper install, uninstall and status.
- **Exit codes**: 0 to 5, so a script knows what went wrong.

### Appearance

Themes, density, size and movement.

- **34 themes and Follow the system**: Light, dark, colour, transparent and high-contrast looks.
- **Eight presets**: A full look in one click.
- **Accent, hue and saturation**: Set the colour of the app.
- **Light and dark tone**: Shift each one.
- **Contrast**: Raise or lower the interface contrast.
- **Window glass**: Set transparency, blur and pane opacity, or reduce it all to solid colours.
- **Interface size and density**: Scale the whole app, and choose normal or compact controls.
- **Row density**: Compact, comfortable or spacious.
- **Panels and sidebar width**: Compact or floating panels, and a sidebar as wide as you need.
- **DIGGER text size**: Small, default or large.
- **Motion**: System, full, reduced or off.
- **Restore the defaults**: With a confirmation.

### Settings, accounts and sync

Settings open in the main window, with their own search.

- **Settings search**: Filter the pages, or search one group.
- **14 settings pages**: General, Appearance, Sources, Accounts and sync, Shortcuts, Extensions, Plugins, Updates, Finds and crates, DIGGER, AI engine, Equalizer, About and Acknowledgements.
- **Start page**: Eight choices for Music, and one for YouTube and Bandcamp.
- **18 interface languages**: Arabic, Chinese (simplified and traditional), Dutch, English, French, German, Indonesian, Italian, Japanese, Korean, Polish, Portuguese, Russian, Spanish, Swedish, Turkish and Ukrainian.
- **Clear the cache**: Artwork and pages. Finds and crates stay.
- **First-run setup**: Six steps for the helper, your tools, notifications and the equalizer. Skip any and come back later.
- **Dusty account**: Sign in once in the browser with an email or a Google account.
- **Sign in without a redirect**: Copy the link, or paste the code if the browser does not return to Dusty.
- **Seven days offline**: Dusty opens without an online check for a week after the last one.
- **Music accounts**: Connect, add, switch or remove Google logins, YouTube channels and Bandcamp accounts.
- **Remembered music accounts**: Your Dusty account can remember which music accounts you use, so a new Mac knows what to connect. `Behind a setting`
- **Library sync**: Finds, crates, notes, the watch list, preferences and appearance on all your Macs. `Behind a setting`
- **Resolve a sync conflict**: Keep this Mac's version or the cloud version.
- **Discogs account**: Connect with a token, check it and disconnect.
- **Discogs token on all your Macs**: Kept encrypted on your Dusty account. `Behind a setting`
- **Send feedback**: Report a bug, an idea or a design problem. Dusty removes tokens and cookies first, and keeps the report if you are offline.
- **About and licences**: Version, links and the notices of the parts Dusty contains.

### Privacy and safety

What stays on the Mac and what DIGGER can never do.

- **Sign-ins stay on the Mac**: Cookies and tokens live in the Keychain or in Dusty's own container. A Discogs token leaves the Mac only if you turn on its sync.
- **Sync carries no passwords**: The synced document has no cookie, token or playback session.
- **DIGGER never buys**: It has no tool to pay, order, bid or contact a seller. Buy opens the seller's page.
- **Limited tools for the engines**: Claude Code and Codex get a pass for one run, over a connection that stays on the Mac.
- **A guard on commands**: Claude Code may run one Dusty command at a time and nothing else.
- **Audio stays on the Mac**: The equalizer and the waveforms listen only to Dusty and keep only loudness.
- **Your files only**: Sound analysis reads files you own and never a YouTube or Bandcamp stream.
- **Sandboxed app**: macOS limits what Dusty can reach.
- **VoiceOver actions**: Hide, move and reorder without a mouse, with the new position spoken.

### Plugins

Small packages that anyone can write. Dusty includes none.

- **Tools for DIGGER**: A plugin can give DIGGER a tool on a web address you approve.
- **Sidebar links**: Under Plugins in the Listen tab.
- **Menu actions**: On songs and albums.
- **Themes**: Built from Dusty's own themes and colours.
- **Review before it runs**: See the addresses and the permissions first. A changed file turns the plugin off.
- **Manage plugins**: Add, reload, open the folder or move one to the Trash.

`Behind a setting` means that it is off until you turn it on. This list describes build 1.0 (1190).

## Install

1. [Download Dusty](https://dusty.agentik-os.com/download). Quit Dusty if it is open, open the disk image and drag Dusty to Applications. If macOS says that Dusty is in use, press Option-Command-Escape, choose Dusty, click Force Quit, and replace it again.
2. Open it and sign in with a free Dusty account, which is required. macOS may ask you to confirm the first launch.
3. Connect the music services you use.

macOS 15.4 or later, Apple silicon and Intel. Signed with Developer ID and notarized by Apple. Current build: 1.0 (1190), beta.

If macOS cannot verify the app, stop and check your download. Keep Gatekeeper enabled. SHA-256 of `Dusty-1.0-1190-universal.dmg`:

```
de69e53a0a6f0f3f045abb42745234ff3360d47f42fc5eb9a44cbf191b4ca949
```

Limits of this build:

- It updates itself. If you have an earlier build, replace it once by hand.
- YouTube can refuse to play a video without a YouTube account. Dusty then shows the reason and a Sign In button.
- It was tested on Apple silicon with macOS 27.2.1. It has not been tested on an Intel Mac or on older macOS versions.
- The AI features need a Claude Code or Codex subscription, or a free local model.

## New since 723

- Music plays on first launch in Europe without a YouTube account.
- When YouTube refuses a video without an account, Dusty shows the reason and a Sign In button instead of a black picture.
- A new loading screen, with one line and one number.
- Dusty updates itself from this version on.
- Dusty closes again after DIGGER's scheduled work.

## New since 710

- Play all works on your YouTube subscriptions, history, home, search and related videos.
- The Bandcamp Listen menu opens your purchases and wishlist.
- YouTube chapters show in the player.
- Many fixes in Bandcamp, Finds and the player.

## Learn to dig

[What is digging?](https://dusty.agentik-os.com/guides/what-is-digging) · [How to dig for music](https://dusty.agentik-os.com/guides/how-to-dig-for-music) · [How to find good music](https://dusty.agentik-os.com/guides/how-to-find-good-music) · [Digging tools compared](https://dusty.agentik-os.com/guides/digging-tools) · [En français](https://dusty.agentik-os.com/fr/guides)

## Permissions

- **Music accounts.** Connect the services you use to see your playlists, purchases and wishlist.
- **Automation.** When you use Claude or ChatGPT with DIGGER, macOS asks whether the DIGGER helper may control Dusty. This lets it search for records and work with your crates. Review it in **System Settings → Privacy & Security → Automation**.
- **Optional features.** Now-playing alerts use notification permission. The equalizer uses audio capture. The free local AI model downloads only when you choose to install it.

## About this repository

This repository holds the signed downloads and release notes. Dusty's source code is private.

Dusty is made by [Agentik OS Inc](https://agentik-os.com/). It is not affiliated with Google, YouTube, Bandcamp or Discogs.
