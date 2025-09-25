# EmbedBuilder Wiki

## Description
EmbedBuilder is a python library that simplifies/shortens discord's long and annoying embed creation process
Instead of writing a ton of repetitive code you could write most really long embeds in 1 line

## Features
- Chainable syntax with aliases
- Automatically handle discord's limits in various ways
- Differentiate 9 different source types such as Interaction and Context seamlessly
- Built in pagination and custom view support
- Thread & forum creation/messaging support
- Dozens of advanced options
- 60+ tests for stability

## Installation
Through PyPI
```
pip install py-embedbuilder
```
From the source:
```
git clone https://github.com/Ypuf/EmbedBuilder
cd EmbedBuilder
```
Build EmbedBuilder:
```
python -m build
```
Install:
```
pip install .
```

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

## Contents
- [Getting Started](https://github.com/Ypuf/EmbedBuilder/wiki/Getting-Started)
- [Core Features](https://github.com/Ypuf/EmbedBuilder/wiki/Core-Features)
- [Advanced Features](https://github.com/Ypuf/EmbedBuilder/wiki/Advanced-Features)

## Issues
Just yell at me, make an issue on the github and ggs i'll fix it soon