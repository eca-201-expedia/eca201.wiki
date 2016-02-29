## Enhancing the library

> The important thing to remember when working on the library is not to back yourself into a corner. If feature enhancements make the library too specialized so broader use cases don't work anymore then the value of a library starts to diminish. As a final exercise we'll look at ways to better the library.

###### xlsconv.py
```python
import csv
from openpyxl import Workbook
from openpyxl.cell import get_column_letter
import sys


class XlsConv(object):

    def __init__(self, src_file, tgt_file):
        self._src_file = src_file
        self._tgt_file = tgt_file
        self._reader = self._create_reader()
        self._wb, self._ws = self._create_workbook("worksheet_title")

        self._convert()
        self._save_workbook()

    def _create_reader(self):
        f = open(r'{0}'.format(self._src_file), 'rU')
        return csv.reader(f)

    def _create_workbook(self, title):
        wb = Workbook()
        ws = wb.worksheets[0]
        ws.title = title
        return (wb, ws)

    def _convert(self):
        print "The source file is %s" % self._src_file
        print "The target file is %s" % self._tgt_file

        print "Begin converting to xlsx..."
        for row_index, row in enumerate(self._reader):
             for column_index, cell in enumerate(row):
                 column_letter = get_column_letter((column_index + 1)) 
                 self._ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell

    def _save_workbook(self):
        dest_filename = r"{0}".format(self._tgt_file)
        self._wb.save(filename=dest_filename)

src_file = "examp.csv"
tgt_file = "examp.xlsx"

conv = XlsConv(src_file, tgt_file)
```

###### Enhancement ideas
* Default target file to change the extension from csv to xlsx.
* Handle a list of csvs of the same type in the current directory.
* Handle a src directory and a target directory.


***

[[ Prev | week07_topic01 ]] | [[ Next | week07_topic03 ]]