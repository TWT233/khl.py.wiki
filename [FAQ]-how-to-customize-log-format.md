# TL;DR

```py
logging.basicConfig(format='%(asctime)s - %(name)s - %(levelname)s - %(message)s')
```

remind: `logging.basicConfig` is available for only the first call

thus if you wanna set other log prop(such as level), please merge all prop into one `logging.basicConfig` call
