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

prefixes in khl.py command are specific to those Commands with DefaultLexer

# Lexer

what's lexer?

lexer is a component to tear down Message content into tokens,
for convenience in making powerful command matching and parsing

lexer is designed according to
[lexical analysis(wikipedia)](https://en.wikipedia.org/wiki/Lexical_analysis)

## Lexer in khl.py

now, there are two kinds of lexer provided by official khl.py:
- DefaultLexer
  - implemented via python package shlex, acts like shell
- RELexer
  - implemented via regex, acts as what user defines

# Why prefixes only available in DefaultLexer

due to current design.

since using a prefix to invoke a command is ubiquitous in games/bots/shells,
khl.py introduces prefix into Command to invoke command as well

but commands using other lexer(such as RELexer) control invoking themselves
(e.g. RELexer uses regexp defined by user to invoke)

so prefixes only available in DefaultLexer