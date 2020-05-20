Code example for GetPixelRGBColor:

```python
from minwinpy import minwinpy

WindowsName="Your windows name"
yourWindows= minwinpy(WindowsName)
yourWindows.SetWindowsName("New Windows Name")

print(yourWindows.GetWindowsName())
```