# Colors class

If you do not want to use `color()` to color your text, you can use the colors class.  
Here is an example using `color()`:  
```python
from termitext import *

print(color("Hello", color = "lightblue", highlight = "red"))
```  
  
  
And here is an example using the colors class:  
```python
from termitext import *

print(colors.fg.lightblue + colors.bg.red + "Hello" + colors.reset)
```  
  
Both of these will yield the same results.  
You can also use this for `format()`:
```python
from termitext import *

print(colors.bold + "Hello" + colors.reset)
```