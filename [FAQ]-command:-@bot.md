# TL;DR

```py
@bot.command(regex=r'^@.*?#\d+(.*)', rules=[Rule.is_bot_mentioned(bot)])
async def mention(m: Message, b: Bot, arg: str):
    await m.reply(f'somebody tagged me with "{arg}"?')
```

trigger this command by: ``@{your bot}[arg]``

## Mention

there is a flaw in this command: you can also trigger this command by: `@{somebody else} @{your bot}`

# Explain

this implementation relies on feature: `RegEx Command`, enabled by simply passing `regex` as an argument of `command()`

the regex `r'^@.*?#\d+(.*)'` focuses on tag marks: the leading `@` and a `#` divides tagged's nickname and id
(the `#` and tagged's id is not displayed in client message, but contained in underlay message content, khl.py command relies on content)