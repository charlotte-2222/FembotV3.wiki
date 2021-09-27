<h1>
<a href="https://github.com/charlotte-2222/FembotV3/blob/main/cogs/music.py">Music!</a></h1>
<p>Music functionality is not a unique perk to Discord bots, however it will soon become rarity as the Google owned company 
<a href="https://www.theverge.com/2021/8/24/22640024/youtube-discord-groovy-music-bot-closure">YouTube</a>
begins to further crack down on larger/public bots. Unfortunately, both Groovy & Rhythm have been hit at this point.<br>
<div align ='center'>
<img src="https://i.imgur.com/dKayD66.png" alt="Rhythm" height=340 width=400>
</div><br>

However, given that Fembot is essentially underneath the radar - I do not expect to be hit with a C&D. If I ever am, of course that particular functionality will be disabled Fembot's / removed services & offerings.


upon running the **^play** command fembot will attempt to create a source via gathering a stream or downloading. The user may either use a YT link or attempt keyword search.

Currently fembot is configured for downloading sources, as it provides the most stable audio performance.


```py


        # If download is False, source will be a dict which will be used later to regather the stream.
        # If download is True, source will be a discord.FFmpegPCMAudio with a VolumeTransformer.
        source = await YTDLSource.create_source(ctx, search, loop=self.bot.loop, download=True)

```

</p>
