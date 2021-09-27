<h1> <a href="https://github.com/charlotte-2222/FembotV3/blob/main/cogs/serverStuff.py">Server Related Code</a>
</h1>
<p>
Code within this category primarily retains to helpful server functions and/or information.

Some key commands include:
* time - A helpful timezone command
* server/serverinfo - Helpful info regarding the server
* info - Info regarding users

There are a few other useful commands, as well as text/voice channel creation tools for admins.

</p>


<h1> <a href="https://github.com/charlotte-2222/FembotV3/blob/main/cogs/missc.py">Miscellaneous Code</a>
</h1>

<p>
Within this category are three commands that in all honesty could moved elsewhere, deleted, or repurposed; with the exception of the staff command.
That oversight in mind, and promptly ignored:

```py
@commands.command(help="This command will return which staff member is online, and their online status.",
                      pass_context=True,
                      aliases=['helpers'])
    async def staff(self, ctx):

```

```py
@commands.command(aliases=["ping", "p"],
                      help="Shows the bot latency from the discord websocket.")
    async def pping(self, ctx):
```

```py
@commands.command(help="Chooses between multiple choices.To denote multiple choices,you should use double quotes.",
                      pass_context=True)
    async def choose(self, ctx, *choices: commands.clean_content):
```

The choose command is virtually useless, and deserves to be deleted entirely; it was written a year ago in the infancy of my learning and this program and is absolute dogshit. If I were to write it again, I simply would just do it better.
</p>