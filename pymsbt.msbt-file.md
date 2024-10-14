This file contains the MSBTFile class, which is a representation of a MSBT binary file.

## MSBTFile class
```python
from pymsbt.msbt import MSBTFile

msbt = MSBTFile("input.msbt")
```

**This class contains the file's sections, and header, specifically:**
* `header: A MSBTHeader object, which contains values such as the file's size and section count.`

* `sections: A list of MSBTSection objects.`
* `LBL1: A LBL1Section object, containing labels and their values.`
* `TXT2: A TXT2Section object, containing texts and their vales.`

* `text_labels: An object that maps labels in the LBL1 section, to texts in the TXT2 section. This object is only for reading their values, as modified values aren't read by MSBTWriter upon writing to a file. Use set_text instead.`
<br>

**This class also contains various utility methods for parsing or writing to MSBT files, such as:**
* `get_text_index(label=str): Returns a index in TXT2.texts that corresponds to the label`
* `set_text(label=str, text=(list of TextComponents)): Sets a text value in TXT2.texts that corresponds to the label.`