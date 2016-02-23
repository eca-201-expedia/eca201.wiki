## Refactoring unnecessary parameters in class methods

> One of the advantages of building a class is sharing data internally with functionality (methods). This reduces the amount of parameter passing. In the last section we isolated the methods into stateless input/output solutions, now we are going to internalize the class specific data in an object and only expose parameters to external data points. For example data the user needs to specify for that method.

###### xlsconv.py
```python
import csv
from openpyxl import Workbook
from openpyxl.cell import get_column_letter
import sys


class XlsConv(object):

    def create_reader(self, src_file):
        f = open(r'{0}'.format(src_file), 'rU')
        return csv.reader(f)

    def create_workbook(self, title):
        wb = Workbook()
        ws = wb.worksheets[0]
        ws.title = title
        return (wb, ws)

    def convert(self, src_file, tgt_file, ws, reader):
        print "The source file is %s" % src_file
        print "The target file is %s" % tgt_file

        print "Begin converting to xlsx..."
        for row_index, row in enumerate(reader):
             for column_index, cell in enumerate(row):
                 column_letter = get_column_letter((column_index + 1)) 
                 ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell
        return ws

    def save_workbook(self, wb, tgt_file):
        dest_filename = r"{0}".format(tgt_file)
        wb.save(filename=dest_filename)
        return wb


conv = XlsConv()

def create_reader(src_file):
    return conv.create_reader(src_file)

def create_workbook(title):
    return conv.create_workbook(title)

def convert(src_file, tgt_file, ws, reader):
    return conv.convert(src_file, tgt_file, ws, reader)


def save_workbook(wb, tgt_file):
    return conv.save_workbook(wb, tgt_file)

src_file = "examp.csv"
tgt_file = "examp.xlsx"

reader = create_reader(src_file)
wb, ws = create_workbook("worksheet_title")

ws = convert(src_file, tgt_file, ws, reader)

save_workbook(wb, tgt_file)
```

###### Moving functions into class as methods
* It was nice to use **delegation** at first with the steps

```python
conv = XlsConv()

def create_reader(src_file):
    return conv.create_reader(src_file)

def create_workbook(title):
    return conv.create_workbook(title)

def convert(src_file, tgt_file, ws, reader):
    return conv.convert(src_file, tgt_file, ws, reader)


def save_workbook(wb, tgt_file):
    return conv.save_workbook(wb, tgt_file)

src_file = "examp.csv"
tgt_file = "examp.xlsx"

reader = create_reader(src_file)
wb, ws = create_workbook("worksheet_title")

ws = convert(src_file, tgt_file, ws, reader)

save_workbook(wb, tgt_file)
```

* But now it would be nice to replace these calls with the class itself.
* This can be done by moving the class to an `__init__` method.

```python
<snip>

class XlsConv(object):

    def __init__(self, src_file, tgt_file):
        reader = self.create_reader(src_file)
        wb, ws = self.create_workbook("worksheet_title")

        ws = self.convert(src_file, tgt_file, ws, reader)

        self.save_workbook(wb, tgt_file)

    def create_reader(self, src_file):
        f = open(r'{0}'.format(src_file), 'rU')
        return csv.reader(f)

    def create_workbook(self, title):
        wb = Workbook()
        ws = wb.worksheets[0]
        ws.title = title
        return (wb, ws)

    def convert(self, src_file, tgt_file, ws, reader):
        print "The source file is %s" % src_file
        print "The target file is %s" % tgt_file

        print "Begin converting to xlsx..."
        for row_index, row in enumerate(reader):
             for column_index, cell in enumerate(row):
                 column_letter = get_column_letter((column_index + 1)) 
                 ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell
        return ws

    def save_workbook(self, wb, tgt_file):
        dest_filename = r"{0}".format(tgt_file)
        wb.save(filename=dest_filename)
        return wb

src_file = "examp.csv"
tgt_file = "examp.xlsx"

conv = XlsConv(src_file, tgt_file)

def create_reader(src_file):
    return conv.create_reader(src_file)

def create_workbook(title):
    return conv.create_workbook(title)

def convert(src_file, tgt_file, ws, reader):
    return conv.convert(src_file, tgt_file, ws, reader)

def save_workbook(wb, tgt_file):
    return conv.save_workbook(wb, tgt_file)

```

* The delegates are dead so just delete them

```python

def create_reader(src_file):
    return conv.create_reader(src_file)

def create_workbook(title):
    return conv.create_workbook(title)

def convert(src_file, tgt_file, ws, reader):
    return conv.convert(src_file, tgt_file, ws, reader)

def save_workbook(wb, tgt_file):
    return conv.save_workbook(wb, tgt_file)

```

* We'll start by looking at all the parameters
    * src_file
    * title
    * tgt_file
    * ws
    * reader
    * wb
* Now where do we expect these things to come from?
    * src_file -> from the creator of the instance.
    * tgt_file -> from the creator of the instance.
    * title -> optionally from the creator of the instance.
    * wb -> new from the openpyxl library.
    * ws -> from the wb.
    * reader -> from a file handle on the src_file.
* The only things we really need from the user are the src/tgt filenames.
* Everything else can be internal to the class.
* First remove the src_file, tgt_file from the methods and add as parameters to the init method.
```python
import csv
from openpyxl import Workbook
from openpyxl.cell import get_column_letter
import sys

class XlsConv(object):

    def __init__(self, src_file, tgt_file):
        self._src_file = src_file
        self._tgt_file = tgt_file

    def create_reader(self):
        f = open(r'{0}'.format(self._src_file), 'rU')
        return csv.reader(f)

    def create_workbook(self, title):
        wb = Workbook()
        ws = wb.worksheets[0]
        ws.title = title
        return (wb, ws)

    def convert(self, ws, reader):
        print "The source file is %s" % self._src_file
        print "The target file is %s" % self._tgt_file

        print "Begin converting to xlsx..."
        for row_index, row in enumerate(reader):
             for column_index, cell in enumerate(row):
                 column_letter = get_column_letter((column_index + 1)).
                 ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell
        return ws

    def save_workbook(self, wb):
        wb.save(filename=self._tgt_file)
        return wb
```

* Next lets examine what's left.
    * title -> optionally from the creator of the instance. --SKIP--
    * wb -> new from the openpyxl library.
    * ws -> from the wb.
    * reader -> from a file handle on the src_file.
* The create workbook method is interesting when you refactor it.
* Since a worksheet is an element of a workbook its ok to only hold onto the workbook.
* When a worksheet needs to be worked on we can reference it from within the workbook.
* Also, the reader needs to be added in init.
```python
import csv
from openpyxl import Workbook
from openpyxl.cell import get_column_letter
import sys

class XlsConv(object):

    def __init__(self, src_file, tgt_file):
        self._src_file = src_file
        self._tgt_file = tgt_file
        self._wb = create_workbook()
        self._reader = create_reader()

    def create_workbook(self):
        wb = Workbook()
        ws = wb.worksheets[0]
        ws.title = "output"
        return wb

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
***

[[ Prev | week06_topic01 ]] | [[ Next | week06_topic03 ]]