## Using classes to organize and share data

###### From last week `xlsconv.py`

* As a warm up exercise re-run the code with the following csv

```bash
col1,col2,col3
val1,val2,val3
val4,val5,val6
```

```python
import csv
from openpyxl import Workbook
from openpyxl.cell import get_column_letter
import sys

class XlsConv(object):
    pass

def create_reader(src_file):
    f = open(r'{0}'.format(src_file), 'rU')
    return csv.reader(f)

def create_workbook(title):
    wb = Workbook()
    ws = wb.worksheets[0]
    ws.title = title
    return (wb, ws)

def convert(src_file, tgt_file, ws, reader):
    print "The source file is %s" % src_file
    print "The target file is %s" % tgt_file

    print "Begin converting to xlsx..."
    for row_index, row in enumerate(reader):
         for column_index, cell in enumerate(row):
             column_letter = get_column_letter((column_index + 1)) 
             ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell
    return ws

def save_workbook(wb, tgt_file):
    dest_filename = r"{0}".format(tgt_file)
    wb.save(filename=dest_filename)
    return wb

src_file = "examp.csv"
tgt_file = "examp.xlsx"

reader = create_reader(src_file)
wb, ws = create_workbook("worksheet_title")

ws = convert(src_file, tgt_file, ws, reader)

save_workbook(wb, tgt_file)
```


* The first step in transforming the list of methods into a class is to wrap it in a class.
* In this step just add as `self, ` as the first parameter to all the functions.
* This converts them from *functions* to *class methods*.
* We'll wrap them one at a time.


    ```python
        import csv 
        from openpyxl import Workbook
        from openpyxl.cell import get_column_letter
        import sys 

        class XlsConv(object):
            pass

        def create_reader(src_file):
            f = open(r'{0}'.format(src_file), 'rU')
            return csv.reader(f)

        def create_workbook(title):
            wb = Workbook()
            ws = wb.worksheets[0]
            ws.title = title
            return (wb, ws) 

        def convert(src_file, tgt_file, ws, reader):
            print "The source file is %s" % src_file
            print "The target file is %s" % tgt_file

            print "Begin converting to xlsx..."
            for row_index, row in enumerate(reader):
                 for column_index, cell in enumerate(row):
                     column_letter = get_column_letter((column_index + 1)).
                     ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell
            return ws

        def save_workbook(wb, tgt_file):
            dest_filename = r"{0}".format(tgt_file)
            wb.save(filename=dest_filename)
            return wb

        src_file = "examp.csv"
        tgt_file = "examp.xlsx"

        reader = create_reader(src_file)
        wb, ws = create_workbook("worksheet_title")

        ws = convert(src_file, tgt_file, ws, reader)

        save_workbook(wb, tgt_file)
    ```




***

[[ Next | week06_topic02 ]]