## Consuming multiple files in current directory

###### Multiple files

* For this enhancement I think its cleaner not to edit the current converter.
* Instead we'll loop over incoming src_files and just run the original converter.
* After succeeding with the tgt_file defaulter add the new MultiConverter class.
* Create a new script file `csv_to_xlsx_multi.py`.
* Import the `MultiConverter`
* Use `sys.argv[1:]` so that you can pass many files.

###### xlsconv.py
```python
import csv
from openpyxl import Workbook
from openpyxl.cell import get_column_letter
import sys, os

class XlsConv(object):

    def __init__(self, src_file, tgt_file=None):
        self._src_file = src_file
        self._tgt_file = set_target(tgt_file)
        self._wb = create_workbook()
        self._reader = create_reader()

 <snip>

class MultiConverter(object):

    def __init__(self, *src_files):
    """
    Note that you cannot specify the tgt_file at this point. 
    Its worth noting that this new class depends on 
    the version of XlsConv that has tgt_file=None capability.
    """
        for src_file in src_files:
            csv_converter = XlsConv(src_file)
            csv_converter.convert()
```

###### csv_to_xlsx_multi.py
```python
from xlsconv import MultiConverter
import sys

MultiConv(sys.argv[1:])
```


***

[[ Prev | week07_topic02 ]] | [[ Next | week07_topic04 ]]