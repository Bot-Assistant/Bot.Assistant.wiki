To keep a common shape for all cogs, it is best to organize the imports properly. We suggest you to take inspiration from this.

# Imports
```py
# 𝗔𝗨𝗧𝗛𝗢𝗥:

# 𝗘𝗫𝗧𝗘𝗥𝗡𝗔𝗟 𝗜𝗠𝗣𝗢𝗥𝗧
# -

# 𝗕𝗢𝗧.𝗔𝗦𝗦𝗜𝗦𝗧𝗔𝗡𝗧 𝗜𝗠𝗣𝗢𝗥𝗧𝗦
# -

# 𝗕𝗢𝗧𝗔𝗦𝗦𝗜𝗦𝗧𝗔𝗡𝗧 𝗕𝗢𝗧 
# -

# 𝗔𝗗𝗗𝗢𝗡
# -
```


# Class
```py
class Example(commands.Cog):
    
    def __init__(self, bot):
        self.bot = bot

    # 𝗘𝗩𝗘𝗡𝗧𝗦
    # Event on Ready
    @commands.Cog.listener()
    async def on_ready(self):
        await eventOnReady.onReady()
```