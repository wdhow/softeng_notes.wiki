# General
### Accessing list items without throwing exceptions
Sometimes you need to grab list items even if you don't know if they exist yet. This can result in exceptions being thrown, but a way to get around that is by converting the list to a dict, then using `dict.get()` to access the list.
```Python
ls = ['a', 'b', 'c']
dict(enumerate(ls)).get(3)
```

### Zipping two lists of uneven lengths together
Useful for generating key/pair values.
```Python
>>> import itertools
>>> list_a = ['a']
>>> list_b = ['b', 'c', 'd']
>>> print(tuple(zip(itertools.cycle(list_a), list_b))
(('a', 'b'), ('a', 'c'), ('a', 'd'))
```

# PyQt5 / PySide2
### Enable automatic re-scaling for high-dpi displays
```Python
from PySide2.QtWidgets import QApplication
from PySide2.QtCore import Qt
QApplication.setAttribute(Qt.AA_EnableHighDpiScaling)
app = QApplication(sys.argv)
```

### Set and access metadata with QStandardItem
Setting
```Python
model = QStandardItemModel()
item = QStandardItem('label')
item.setData(['useful','information','here'], Qt.UserRole)
model.appendRow(item)
```

Getting
```Python
metadata = model.data(model.index(0,0), Qt.UserRole)
```