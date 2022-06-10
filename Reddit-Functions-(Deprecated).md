<h1><a href="https://github.com/charlotte-2222/FembotV3/blob/main/cogs/reddit.py">Reddit Commands<br>Now Deprecated!</a></h1>

<p>
This category of commands utilizes <a href="https://praw.readthedocs.io/en/stable/">The Python Reddit API Wrapper</a>. While APRAW would be more optimal in this situation, given that the bot is Asynchronous:

* ~~I can't be fucked~~ 
    * For longevity purposes, it would've been better to use AsyncPraw, but again - see below. 
* The bot isn't utilized nearly enough to necessitate that.

That said:

The reddit commands offer basic things such as a **dog** command, and a **cat** command. These are basic because every bot has one.

Essentially, these will choose a random post (provided it isn't stickied) and return it. I can specify whether to return a 'hot', 'new', or any of the other ridiculous reddit trigger words for posts. 

```py
submissions = reddit.subreddit('catswhoyell').hot()
        post_to_pick = random.randint(1, 20)
        for i in range(0, post_to_pick):
            submission = next(x for x in submissions if not x.stickied)
```

</p>