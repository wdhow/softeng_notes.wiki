# General
### Accessing list items without throwing exceptions
Sometime you need to grab list items even if you don't know if they exist yet. This can result in exceptions being thrown, but a way to get around that is by converting the list to a dict, then using `dict.get()` to access the list.
```Python
ls = ['a', 'b', 'c']
dict(enumerate(ls)).get(3)
```

# PyQt5 / PySide2
### Enable automatic re-scaling for high-dpi displays
```Python
from PySide2.QtWidgets import QApplication
from PySide2.QtCore import Qt
QApplication.setAttribute(Qt.AA_EnableHighDpiScaling)
app = QApplication(sys.argv)
```