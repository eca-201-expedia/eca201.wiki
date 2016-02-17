## Using classes to organize and share data

###### Current layout
* Files

    ```bash
    csv_to_xlsx.py
    xlsconv.py
    ```
* `csv_to_xlsx.py`

    ```python
    import sys
    from xlsconv import XlsConv
    src_file = sys.argv[1]
    tgt_file = sys.argv[2]

    conv = XlsConv(src_file, tgt_file)
    conv.convert()

    print "Success!"
    ```

* `xlsconv.py`

    ```python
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
        wb.save(filename=tgt_file)
        return wb
    ```


* The first step in transforming the list of methods into a class is to wrap it in a class.
* In this step just add as `self, ` as the first parameter to all the functions.
* This converts them from *functions* to *class methods*.
* So wrapping in a class.


    ```python
    import csv
    from openpyxl import Workbook
    from openpyxl.cell import get_column_letter
    import sys

    class XlsConv(object):

        def __init__(self):
            pass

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
                     column_letter = get_column_letter((column_index + 1)).
                     ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell
            return ws

        def save_workbook(self, wb, tgt_file):
            wb.save(filename=tgt_file)
            return wb
    ```




***

[[ Prev | week05_topic02 ]] | [[ Next | week05_topic04 ]]