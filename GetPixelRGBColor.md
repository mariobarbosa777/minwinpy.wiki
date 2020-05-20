Code example for GetPixelRGBColor:

```python
from minwinpy import minwinpy

#x, y pixel to get RGB color 
pos=[497,72]

WindowsName="Your windows name"
yourWindows= minwinpy(WindowsName)

print (yourWindows.GetPixelRGBColor(pos))



```