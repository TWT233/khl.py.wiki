# TL;DR

```py
logging.basicConfig(format='%(asctime)s - %(name)s - %(levelname)s - %(message)s')
```

remind: `logging.basicConfig` is available for only the first call

thus if you wanna set other log prop(such as level), please merge all prop into one `logging.basicConfig` call

FYI: [[FAQ] log to file](../%5BFAQ%5D-log-to-file)

---

khl.py use standard logging library to log, thus you can modify its behavior easily via standard way

recommend: the official HOWTO: https://docs.python.org/3/howto/logging.html
