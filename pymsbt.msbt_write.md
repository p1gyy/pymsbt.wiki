This file contains the MSBTWriter class, which is used to write a edited MSBTFile class to a file.

## MSBTWriter class
```python
from pymsbt.msbt import MSBTFile
from pymsbt.msbt_writer import MSBTWriter

msbt = MSBTFile("input.msbt")
writer = MSBTWriter(msbt, "output.msbt") # specifying filepath is optional
```

