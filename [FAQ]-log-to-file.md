# TL;DR

1. move all log to file, not preserve console log
```py
logging.basicConfig(filename='/path/to/your/log', encoding='utf-8')
```

2. stream to file and console
```py
h = logging.FileHandler('/path/to/your/log', encoding='utf-8')
h.setFormatter(logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s'))
logging.getLogger('khl').addHandler(h)
```

_`setFormatter()` since `h`'s default formatter is unfriendly for debugging_

---

khl.py use standard logging library to log, thus you can modify its behavior easily via standard way

recommend: the official HOWTO: https://docs.python.org/3/howto/logging.html

