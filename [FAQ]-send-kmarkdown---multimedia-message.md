```py
@bot.command()
async def multimedia(msg: Message):
    await msg.reply('''(spl)some secret(spl)''', type=MessageTypes.KMD)
    await msg.reply('https://link.to/your/image', type=MessageTypes.IMG)
```

for more msg type, please refer to MessageTypes

when send/reply IMG/VIDEO/AUDIO etc. multimedia message, the content should be filled with a link str