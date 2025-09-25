EmbedBuilder has some cool QoL stuff that is on the more advanced side of things

## Chunking (Handling Long Descriptions)
```py
await EmbedBuilder(ctx).desc("Lorem ipsum..." * 5000).send()
```
Long descriptions are automatically split across multiple embeds
- Finds the nearest "natural" place to make a break and then continues the next embed from there.
- Default is 10 messages (10 embeds) before it stops sending to the channel
- Titles on later embeds get a "(continued)" suffix to make it clear they belong together.

Change limits:
```py
.set_max_embeds(5) # Stops after 5 messages (5 embeds)
```

## Pagination
Custom pages with navigation buttons
```py
await EmbedBuilder(ctx) \
    .enable_pagination() \ # Required, sets the builder type to pages
    .add_page(title="Page 1", description="First page") \
    .add_page(title="Page 2", description="This page has a footer", footer_text="Woah!", footer_icon_url="https://bigrat.monster/") \ # These default to .set_footer()
    .add_page(title="Page 3", description="Third page", author_name="Epic!", colour=discord.Colour.Red()) \
    .send()
```
Aliases: `.page()`

## Editing Existing Messages
```py
old_msg = await EmbedBuilder(ctx).set_title("Original").send()
await EmbedBuilder(ctx) \
    .edit_message(old_msg[0]) \
    .set_title("Updated!") \
    .send()

# Keeps old title:
await EmbedBuilder(ctx) \
    .edit_message(old_msg[0]) \
    .set_description("Added a description!") \
    .send()
```
Aliases: `.edit()`

## Auto Delete
```py
await EmbedBuilder(ctx) \
    .set_title("Temporary") \
    .set_delete_after(30) \
    .send()
```
Deletes message after 30 seconds. (I may add more precision in the future?)

Aliases: `.delete_after()`, `.delete()`

## Silent / TTS / Suppression
```py
.set_silent(True)          # no notification ping
.set_tts(True)             # text-to-speech
.set_suppress_embeds(True) # hides other embeds in the message
```
Aliases: `.silent()`, `.tts()`, `.suppress()`, `.suppress_embeds()`
## Mention/Reply Behaviour
```py
.set_reply(True)          # reply to command message
.set_reply(False)         # send normally
.set_mention_author(True) # ping the author when replying
```
Aliases: `.reply()`, `.mention_author()`
## Stickers
```py
.set_stickers([sticker1, sticker2])
.add_sticker(sticker3)
```
Aliases: `.stickers()`, `.sticker()`

## Threads & Forums
### Create a Thread
```py
await EmbedBuilder(ctx) \
    .set_title("Discussion") \
    .create_thread("New thread!", auto_archive_duration=1440) \
    .send()
```
Aliases: `.thread()`

### Create a Forum Thread
```py
await EmbedBuilder(forum_channel) \
    .create_forum_thread("Bug report", content="Extra info here") \
    .set_description("Embed text inside thread") \
    .send()
```
Aliases: `.forum()`, `.forum_thread()`, `.create_forum()`