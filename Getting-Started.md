# Getting Started
## Installation
Install from PyPI:
```
pip install py-embedbuilder
```

Requires discord.py 2.0+. Python 3.11 is tested, but earlier versions may also work.
## Example
```py
import discord
from discord.ext import commands
from embedbuilder import EmbedBuilder

bot = commands.Bot(command_prefix="!")

@bot.command()
async def hello(ctx):
    await EmbedBuilder(ctx).set_title("Hello").set_description("World!").send()
```
Which works for Slash Commands equally as well

```py
@bot.tree.command(name="hello")
async def hello(interaction: discord.Interaction):
    await EmbedBuilder(ctx).set_title("Hello").set_description("This is ephemeral now!").set_ephemeral().send()
```

## More info
- [Core Features](https://github.com/Ypuf/EmbedBuilder/wiki/Core-Features)

***
This page is really only about getting to a working embed so it's just a copy of the Home page stuff but a lil less info overload