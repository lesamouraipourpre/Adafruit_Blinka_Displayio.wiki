# Core CircuitPython

The UI (DisplayIO) in CircuitPython is single-threaded. This is controlled by the Supervisor and it is impossible to change a value affecting the UI while a display refresh is underway.

# Blinka DisplayIO

I don't believe it is possible to write a single-threaded UI for Blinka such that code and libraries for CircuitPython will run on Blinka without modification even using tools such as async/await.

Therefore the UI for Blinka is multi-threaded. This poses a problem whereby it is possible to change a value affecting the UI while a refresh is underway. This results in the updated area not being correctly marked for dirty rectangle checking.

The proposed solution is to borrow and modify the UI thread safety from Android. In Android, all changes to values affecting the UI must be done by the UI thread which updates the screen. The solution implemented here doesn't use the thread switching of Android but instead makes all the methods which affect the UI synchronized using a `threading.RLock` and a `with __lock__:` block provided by a decorator:
```python
import threading

# Single shared lock for DisplayIO
__lock__ = threading.RLock()

def synchronized(func):
    def synchronize(*args, **kwargs):
        with __lock__:
            return func(*args, **kwargs)

    return synchronize
```

Example method on Display
```python
@synchronized
def fill_row(self, y: int, buffer: WriteableBuffer) -> WriteableBuffer:
```

This implementation requires no knowledge about it and should operate transparently to the end user.

This is currently on separate branch called [locking-refresh](https://github.com/lesamouraipourpre/Adafruit_Blinka_Displayio/tree/locking-refresh) and not merged into [display-core](https://github.com/lesamouraipourpre/Adafruit_Blinka_Displayio/tree/display-core).