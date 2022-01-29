# TL; DR

1. change default prefix('/') -> '.' & '。'

declare command with prefix defined in command():
```py
@bot.command(prefix=['.', '。'])
async def foo(msg: Message):
    ...
```

2. change prefix in runtime(global):
```py
@bot.command()
async def new_prefix(b: Bot, *prefixes: str):
    b.command.update_prefixes(*prefixes)
```

3. change prefix in runtime(single command):
```py
@bot.command()
async def new_prefix(b: Bot, name: str, *prefixes: str):
    lexer = b.command.get(name).lexer
    if isinstance(lexer, DefaultLexer):
        lexer.prefixes = set(prefixes)
```
---