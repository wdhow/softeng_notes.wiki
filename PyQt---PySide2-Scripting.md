### Enable automatic re-scaling for high-dpi displays
```Python
from PySide2.QtWidgets import QApplication
from PySide2.QtCore import Qt
QApplication.setAttribute(Qt.AA_EnableHighDpiScaling)
app = QApplication(sys.argv)
```
[ref](https://stackoverflow.com/questions/24367355/automatic-rescaling-of-an-application-on-high-dpi-windows-platform)