# General
### Accessing list items without throwing exceptions
Sometimes you need to grab list items even if you don't know if they exist yet. This can result in exceptions being thrown, but a way to get around that is by converting the list to a dict, then using `dict.get()` to access the list.
```Python
ls = ['a', 'b', 'c']
dict(enumerate(ls)).get(3)
```

### Zipping two lists of uneven lengths together
Useful for flattening lists:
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

### Using and extending from .ui files
We can use `QUiLoader` to import a .ui file:
```Python
from PySide2 import QDialog, QtUiTools

class TestApp(QtDialog):
    def __init__(self):
        super(TestApp, self).__init__()
        self.window = QtUiTools.QUiLoader().load('Form.ui')
    
    def show(self):
        self.window.show()
```
In the above code, we can make modifications to the UI (populating widgets, connecting signals, etc) by refering to the child elements of `self.window`.


### Passing arguments to Qt callbacks
```Python
combo.currentTextChanged[str].connect(lambda state, row=row: self.plugin_version_changed(state, row))
```


### Ordered dictionaries
Ordered dictionaries are useful. Use `collections.OrderedDict`:

```Python
>>> from collections import OrderedDict
>>> d = OrderedDict()
>>> d['a'] = 0
>>> d['b'] = 1
>>> d['c'] = 2
>>> print(d)
OrderedDict([('a', 0), ('b', 1), ('c'), 2)])
```