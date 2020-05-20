PressKeycode example

```python
from minwinpy import minwinpy

WindowsName="Your windows name"
yourWindows= minwinpy(WindowsName)
print (yourWindows.PressKey("e",pressTime=0.1))

```