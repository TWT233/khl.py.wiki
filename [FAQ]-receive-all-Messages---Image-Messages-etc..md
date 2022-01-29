1. use RELexer:
```py
@bot.command(regex=r'[\s\S]*')
async def foo(msg: Message):
    print(msg.content)
```

2. register handler in `client`:
```py
async def foo(msg: Message):
    print(msg.content)


bot.client.register(MessageTypes.TEXT, foo)
```
to register image messages handler, call register() with MessageTypes.IMAGE as 1st argument

for other types message(AUDIO/VEDIO...), it's the same

---