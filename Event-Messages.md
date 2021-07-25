<h1>Fembot already has many event callable features, and has the capability to expand further past that. Most of these commands are fairly simple.</h1>

<h3><a href="https://github.com/charlotte-2222/FembotV3/blob/main/cogs/events.py">Passive Server events</a>

* Welcome Messages
* Member removal messages
* Command error messages
* Activity status
* Console status / printing
</h3>

<h3><a href="https://github.com/charlotte-2222/FembotV3/blob/main/cogs/omevent.py">Special Cases/On-Message</a></h3>
<h4>Fembot is capable of using listeners to respond to message events. These events can be hard-coded and randomized for increased effectiveness.
Ex:

```
@commands.Cog.listener()
    async def on_message(self, message):
        author = message.author
```
</h4>