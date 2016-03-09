```
import csv
from openpyxl import Workbook
from openpyxl.cell import get_column_letter
import sys, os

class XlsConv(object):

    def _set_tgt_file(self, tgt_file):
        if not tgt_file:
            return os.path.splitext(self._src_file)[0] + ".xlsx"
        return tgt_file

    def __init__(self, src_file, tgt_file=None):
        self._src_file = src_file
        self._tgt_file = self._set_tgt_file(tgt_file)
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
#tgt_file = "examp.xlsx"

conv = XlsConv(src_file)
```