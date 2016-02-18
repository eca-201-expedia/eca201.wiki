## Overriding target with default value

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

    def create_workbook(self):
        wb = Workbook()
        ws = wb.worksheets[0]
        ws.title = "output"
        return wb

    def set_target(self, tgt_file):
        if not tgt_file:
            file_name, file_ext = os.path.splitext(self._src_file)
            return file_name + ".xlsx"
        else:
            return tgt_file

    def create_reader(self):
        f = open(r'{0}'.format(self._src_file), 'rU')
        return csv.reader(f)

    def convert(self):
        print "The source file is %s" % self._src_file
        print "The target file is %s" % self._tgt_file
        ws = self._wb.worksheets[0]

        print "Begin converting to xlsx..."
        for row_index, row in enumerate(self._reader):
             for column_index, cell in enumerate(row):
                 column_letter = get_column_letter((column_index + 1)).
                 ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell

    def save_workbook(self):
        self._wb.save(filename=self._tgt_file)
```

###### Enhancement ideas
* Default target file to change the extension from csv to xlsx.
* Handle a list of csvs of the same type in the current directory.
* Handle a src directory and a target directory.


***

[[ Prev | week06_topic03 ]] | [[ Next | week06_topic05 ]]