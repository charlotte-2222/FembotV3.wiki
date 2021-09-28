<h1>
<a href="https://github.com/charlotte-2222/FembotV3/blob/main/cogs/insp.py">After hours of searching...</a>
</h1>
<p>
After several hours of the course of a day or two, I'd finally found the right tools to implement <a href = "https://inspirobot.me/"> Inspirobot's API</a> into my bot for my users to play with. I'm happy I did so, as this is easily the most used 'fun' feature. However the road in getting there was hard as hell.

I came across several repositories in which I could take *inspiration* 

* <a href="https://github.com/kishlaya/inspirobot-bot">One written in Coffee Script...</a>
* <a href="https://inspirobot.me/api?generate=true">Generators for scraping..</a>
* <a href="https://pypi.org/project/insprio/">The one that finally did it for me...</a>

there were of course a few other sources that had popped up at the time, particularly in .Js and Dart; but I'm not going to link those nor did I dive into looking at them more than a few moments. My primary inspiration came from inspirobot itself ofc, and then the repositories I looked through thereafter.

The inspiro.py wrapper works flawlessly, especially asynchronously. My users quite literally able to spam the command as often as they'd like (within the parameters of my cooldown)


```py


@commands.command(help="Gives you an inspirational quote"
                           " for to help you throughout the day.",
                      aliases=["insp",
                               "spire",
                               "motivate"])
    @commands.cooldown(1, 3, commands.BucketType.user)
    async def inspire(self, ctx):
        try:
            quote = inspirobot.generate()
            e = discord.Embed(title=":eye::lips::eye: | Inspiration :sparkles:",
                              colour=discord.Colour.random()
                              )
            e.set_image(url=quote.url)
            await ctx.reply(embed=e)
        except:
            pass

    @commands.command(aliases=["flow",
                               "fq",
                               "flow_quotes"],
                      help="offers inspirational flow quotes")
    async def flow_q(self, ctx):
        flow = inspirobot.flow()
        for quote in flow:
            await ctx.send(quote.text, tts=True)

```

</p>
