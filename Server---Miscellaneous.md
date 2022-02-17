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


***


<h2> <a href="https://github.com/charlotte-2222/FembotV3/blob/main/cogs/serverStuff.py"><em>2/17/2022 Server Based Updates</em></a>
</h2>
<p>
<h3> LOTTA STUFF INCOMING </h3>
So I spent a great deal of time doing server related things with both this bot, and with <a href="https://discord.gg/9GJKeHU2FK">The Breakfast Club's</a> discord server. I care about both deeply, and the general / overall community. <strong>I enjoy my work, and enjoy making people happy - and I want to foster a fun and positive atmosphere.</strong> <br><br>

<em> That all said</em>
I've done what I can to make sure things are as seamless as possible for most people while they do certain things (i.e.,<strong> Playing on our new Minecraft server - if they wish to check it's online status, they can simply <em>use Fembot to ping it prior to getting on MC!</em></strong>... it will also tell that user a whole host of information, such as player count on the server at that current time, Versioning, ping, and such.)<br>
```py
@commands.command(aliases=['ping_minecraft',
                               'minecraft_status',
                               'mc_status',
                               'mc_ping'],
                      hidden=False,
                      description="Pinging the Breakfast Club server for uptime / Availabilitity")
    async def ping_mc_server(self, ctx):
        try:
            server = MinecraftServer(str("breakfastclub.my.pebble.host"), port=25606)
            status = server.status()
            online = status.players.online
            max_players = status.players.max
            ping = round(status.latency)
            version = status.raw['version']['name']
            up = discord.Embed(title="`The Breakfast Club Minecraft Server`",
                               description=f"Response time: {ping}\n"
                                           f"Online: :white_check_mark:\n"
                                           f"Version: {version}\n"
                                           f"Max Players: {max_players}\n\n"
                                           f"**Server Address:**\n"
                                           f"`breakfastclub.my.pebble.host`",
                               colour=discord.Colour.green(),
                               timestamp=datetime.utcnow()
                               )
            up.add_field(name="Players Online Now", value=f"{online}\n")
            msg = await ctx.send(embed=up)
        except (ConnectionRefusedError,
                OSError
                ) as e:
            offline = discord.Embed(
                title=":exclamation: The Server is offline :exclamation:",
                description="Sorry kids, the server is currently unavailable. "
                            "Check back later. It's possible that the server is either under maintenance,"
                            "or has briefly undergone a reset. Thank you for understanding.",
                colour=discord.Color.red(),
                timestamp=datetime.utcnow()
            )
            offline.add_field(name="Error:", value=f"{e}")
            msg = await ctx.send(embed=offline)
           
```
<br><br>
<h3>A DATABASE!<em> (this one is my favorite ngl)</em></h3>
<br>
So within our Discord server, our members say a lot of stupid, weird, or otherwise weird... <em>shit</em>. And so we've been quoting these people to forever memorialize them in the server. Problem is, they get quoted in a channel, and you have to scroll up a long ways to find that golden egg from weeks ago. Additionally, if you're an admin - and you don't like that you've been quoted on this certain thing... you can simply delete it.<br>
<em>How do we fix this?</em><br>
<strong>Storing the quotes to a <em>database</em></strong>
<br><br>
This is rather simple. A db/table was created, a user types:<br>

`^quote @somePoorPerson#0000 and whatever they said that will come back to haunt them later on`

<br>

And suddenly... 

![image](https://user-images.githubusercontent.com/67248738/154516534-3510e5d9-13f9-420c-baf6-b0575b1be627.png)
<br>
And sometimes things like:<br>
![image](https://user-images.githubusercontent.com/67248738/154517707-58af4514-ddd7-4f6a-b966-d2d127a764da.png)
<br>
So as you can see- it's rather useful for <em>dredging up the past</em>, at least to have a good laugh!<br>
![image](https://user-images.githubusercontent.com/67248738/154518014-bfec05f9-5335-42ff-8e81-c3598f8b1200.png)
<br><br>
Broken down into code, Fembot can not only quote a user, but you can also <em>get quote by user, as well as find a random quote across the entire database</em><br>

```py
@commands.command(help="Adds a quote of the mentioned user to Fembot's Database",
                      hidden=False,
                      aliases=['qt'])
    @commands.cooldown(1, 3, commands.BucketType.user)
    async def quote(self, ctx, *, message: str):
        # split the message into words
        string = str(message)
        temp = string.split()

        # take the username out
        user = temp[0]
        del temp[0]

        # join the message back together
        text = " ".join(temp)

        if user[1] != '@':
            await ctx.reply("Use ```@[user] [message]``` to quote a person")
            return

        uniqueID = hash(user + message)

        # date and time of the message
        time = datetime.now()
        formatted_time = str(time.strftime("%a, %d %b %Y %H:%M:%S"))

        # find if message is in the db already
        cursor.execute("SELECT count(*) FROM quotes WHERE hash = ?", (uniqueID,))
        find = cursor.fetchone()[0]

        if find > 0:
            return

        # insert into database
        cursor.execute("INSERT INTO quotes VALUES(?,?,?,?)", (uniqueID, user, text, formatted_time))
        await ctx.reply("Quote successfully added")

        db.commit()

        # number of words in the database
        rows = cursor.execute("SELECT * from quotes")

        # log to terminal
        print(str(len(rows.fetchall())) + ". added - " + str(user) + ": \"" + str(
            text) + "\" to database at " + formatted_time)

```
<br><br>

```py
 @commands.command(help="Tag a user to pull one of their quotes from the database (randomly chosen)",
                      aliases=['gq'],
                      hidden=False)
    @commands.cooldown(1, 3, commands.BucketType.user)
    async def getquote(self, ctx, message: str):
        # sanitise name
        user = (message,)

        try:
            # query random quote from user
            cursor.execute("SELECT message,date_added FROM quotes WHERE user=(?) ORDER BY RANDOM() LIMIT 1", user)
            query = cursor.fetchone()

            # adds quotes to message
            output = "\"" + str(query[0]) + "\""

            # log
            print(message + ": \"" + output + "\" printed to the screen " + str(query[1]))

            # embeds the output to make it pretty
            style = discord.Embed(name="responding quote",
                                  description="- " + message + " " + str(query[1]),
                              colour=discord.Color.random())
            style.set_author(name=output)
            await ctx.reply(embed=style)

        except Exception:

            await ctx.reply("No quotes of that user found")

        db.commit()
```
<br><br>

```py
@commands.command(help="Pull a random quote from the database (across all users)",
                      aliases=['rq'],
                      hidden=False)
    @commands.cooldown(1, 3, commands.BucketType.user)
    async def randomquote(self, ctx):

        cursor.execute("SELECT user,message,date_added FROM quotes ORDER BY RANDOM() LIMIT 1")
        query = cursor.fetchone()

        # log
        print(query[0] + ": \"" + query[1] + "\" printed to the screen " + str(query[2]))

        # embeds the output
        style = discord.Embed(name="responding quote",
                              description="- " + str(query[0]) + " " + str(query[2]),
                              colour=discord.Color.random())
        style.set_author(name=str(query[1]))
        await ctx.send(embed=style)

```
<br><br>
<h4>Lastly regarding the DB</h4>

* I have added a cooldown to the commands to prevent spamming
* There is "members table" included in the DB - there are plans in place to replace the text file with this table for the "thicc" command

</p>