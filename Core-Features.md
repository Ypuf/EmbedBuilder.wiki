# Core Features
These are how you *build* embeds with embedbuilder. All methods can be chained together and you ALWAYS finish with .send(), do not be like me and forget constantly 

## Title & Description
```py
await EmbedBuilder(ctx) \
    .set_title("My Title") \
    .set_description("This is the description text") \
    .send()
```
- Title limit: 256 chars
- Description limit: 4096 chars, past that it starts chunking (add link for advanced features later). 

Aliases:  `.title()`, `.description()`, `.desc()`

## Colours
```py
.set_colour(discord.Color.red())  # standard colors
.set_colour(0x00FF00)             # hex value
```
Aliases: `.set_color`, `.color`, `.colour`

## URLs (Clickable titles)
```py
.set_title("any text") # requires any title to work
.set_url("https://bigrat.monster/")
```
Makes the title into a clickable link

## Author
```py
.set_author("Ypuf Wuz Here", icon_url="https://example.com/icon.png", url="https://bigrat.monster/")
```
Aliases: `.author()`

## Footer
```py
.set_footer("Powered by EmbedBuilder", icon_url="https://example.com/icon.png")
```
Aliases: `.footer()`

## Fields
```py
.add_field("Name", "Value", inline=True)
.add_field("Another", "More text") # inline is False by default
```
Multiple fields at once:

Tuple input is, (Field Title, Field Value, Inline)
```py
fields = [
    ("First", "Value", True),
    ("Second", "Another value", False)
    ("Third", "More values") # youd never guess what inline is by default
]
await EmbedBuilder(ctx).add_fields(fields).send()
```
Aliases: `.field()`, `.fields()`

## Images & Thumbnails
```py
.set_thumbnail("https://example.com/thumb.png") # small, top-right
.set_image("https://example.com/big.png")       # large, bottom
```
Aliases: `.thumb()`, `.img()`

## Files & Attachments
```py
.set_file_path("./local_image.png")
.add_file(discord.File("another_file.txt"))
```
Aliases: `.file_path()`, `.f_path()`, `.file()`, `.f()`

## Message Content
```py
.set_content("This text appears above the embed")
```
Aliases: `.content()`

## Timestamps
```py
.set_timestamp()                  # current time
.set_timestamp(datetime_object)   # custom time
.set_timezone("America/New_York") # change timezone
```
Aliases: `.timestamp()`

## Ephemeral
Make the message only appear to the sender (Only works in Interaction commands, context menus or component interactions)

EmbedBuilder will automatically make the message non ephemeral if in a context that can't handle ephemeral messages
```py
.set_ephemeral()
```
Aliases: `.ephemeral()`

## More info:
- [Advanced Features](https://github.com/Ypuf/EmbedBuilder/wiki/Advanced-Features)
