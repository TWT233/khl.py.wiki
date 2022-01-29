register handler in `client` with :
```py
async def foo(msg: Message):
    print(msg.content)


bot.client.register(MessageTypes.IMAGE, foo)
```
this snippet register a handler for image message to the bot

for other types message(AUDIO/VEDIO...), alter the 1st param in register() call to MessageTypes.XXX (refer to the MessageTypes for all supported types)