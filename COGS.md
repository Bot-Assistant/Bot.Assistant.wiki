To keep a common shape for all cogs, it is best to organize the imports properly. We suggest you to take inspiration from this.

# Imports
* 𝗘𝗫𝗧𝗘𝗥𝗡𝗔𝗟 𝗜𝗠𝗣𝗢𝗥𝗧
    * -
* 𝗕𝗢𝗧.𝗔𝗦𝗦𝗜𝗦𝗧𝗔𝗡𝗧 𝗜𝗠𝗣𝗢𝗥𝗧𝗦
    * Handlers
    * Services
    * Settings
* 𝗕𝗢𝗧𝗔𝗦𝗦𝗜𝗦𝗧𝗔𝗡𝗧 𝗕𝗢𝗧
* 𝗔𝗗𝗗𝗢𝗡
    * Init
    * Commands
    * Events
    * Handlers
    * Services
    * Settings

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
* 𝗘𝗩𝗘𝗡𝗧𝗦
* 𝗔𝗨𝗧𝗢𝗖𝗢𝗠𝗣𝗟𝗘𝗧𝗘
* 𝗖𝗢𝗠𝗠𝗔𝗡𝗗𝗦
```py
class Example(commands.Cog):
    
    def __init__(self, bot):
        self.bot = bot


    # 𝗘𝗩𝗘𝗡𝗧𝗦
    # Event on Ready
    @commands.Cog.listener()
    async def on_ready(self):
        await eventOnReady.onReady()


    # 𝗔𝗨𝗧𝗢𝗖𝗢𝗠𝗣𝗟𝗘𝗧𝗘
    # Autocomplete for example
    async def getExample(ctx: discord.AutocompleteContext):
    return []


    # 𝗖𝗢𝗠𝗠𝗔𝗡𝗗𝗦
    # Commands groups
    groupExample = discordCommands.SlashCommandGroup(init.cogName, "Example description")
    groupSub = groupLevelSystem.create_subgroup("subExample", "Exemple sub description")

    # Verify if the bot has the prerequisites permissions
    @groupExample .command(name="requirements", description="Check the prerequisites permissions of the addon.")
    async def cmdPermissions(self, ctx: commands.Context):
        await DiscordLogger.info(ctx, init.cogName, ctx.author.name + " has used the requirements command.", str(ctx.command))
        await commandRequirements.checkRequirements(ctx)



def setup(bot):
    if debug: Logger.debug("Example")
    handlerDatabaseInit.databaseInit()
    bot.add_cog(Example(bot))
```