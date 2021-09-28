<h1>
<a href="https://github.com/charlotte-2222/FembotV3/blob/main/cogs/imageFun.py">Image related commands</a>

<p>Fembot has several image related commands that are either 'hard coded' or depend on an pull from an online source.

These are all rather straight forward, and you can look through the code for greater detail. If you're a user, run the **help** command.
The only outlying commands in this category are:

* The avatar command
```py
@commands.command(help="See a member's avatar")
    async def avatar(self, ctx, *, user: Union[discord.Member, discord.User] = None):
        user = user or ctx.author
        avatar = user.avatar_url_as(static_format='png')
```

* Bezos command

```py
@commands.command(pass_context=True)
    async def bezos(self, ctx, *, text: str=None):
```


Other notable commands:

* Magik
* Deepfry
* RIP
* beans

</p>

