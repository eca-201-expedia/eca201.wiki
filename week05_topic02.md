## Implementing method stubs

###### create_reader
* Looking at the reader code.

    ```python
    dest_filename = r"{0}".format(tgt_file)

    f = open(r'{0}'.format(src_file), 'rU')

    #csv.register_dialect('colons', delimiter=':')

    #reader = csv.reader(f, dialect='colons')
    reader = csv.reader(f)
    ```
* The `dest_filename` belongs with the save portion of the code.
* Lets move it first.
```python
<snip>
    dest_filename = r"{0}".format(tgt_file)

    print "Saving the converted file..."
    wb.save(filename = dest_filename)
```
* It looks like the method should roughly take a `src_file` and return a `reader`.

    ```python
    def create_reader(src_file):
        f = open(r'{0}'.format(src_file), 'rU')
        return csv.reader(f)
    ```
* Then we'll need to call the new method to keep it working.
* Run the script and see if it generates an xlsx.
    1. Navigate to the class.
    2. Source your venv.
    3. run `python csv_to_xlsx.py`.
    4. Debug.
 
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

    def create_workbook():
        pass

    def convert():
        pass

    def save_workbook():
        pass

    src_file = "examp.csv"
    tgt_file = "examp.xlsx"

    reader = create_reader(src_file)

<snip>
    ```

###### create_workbook
* Looking at the workbook code.

    ```python
    wb = Workbook()
    ws = wb.worksheets[0]
    ws.title = "output.xlsx"
    ```
* Hmm, needs to return a `wb` and a `ws`?
* We'll press forward using a new python technique to return two objects.
* This will get refactored out with the class `__init__` method anyway.

    ```python
    def create_workbook(title):
        wb = Workbook()
        ws = wb.worksheets[0]
        ws.title = title
        return (wb, ws)
    ```

* Now we'll call it in the script.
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

    def convert():
        pass

    def save_workbook():
        pass

    src_file = "examp.csv"
    tgt_file = "examp.xlsx"

    reader = create_reader(src_file)
    wb, ws = create_workbook("worksheet_title")

<snip>
    ```
* Re-run the script and verify it still works.

###### convert
* Looking at the convert code.

    ```python
    print "The source file is %s" % src_file
    print "The target file is %s" % tgt_file

    print "Begin converting to xlsx..."
    for row_index, row in enumerate(reader):
        for column_index, cell in enumerate(row):
            column_letter = get_column_letter((column_index + 1)) 
            ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell
    ```
* Needs `src_file`, `tgt_file`, `ws`, `reader`
* Should return the `ws`

    ```python
    def convert(src_file, tgt_file, ws, reader):
        print "The source file is %s" % src_file
        print "The target file is %s" % tgt_file

        print "Begin converting to xlsx..."
        for row_index, row in enumerate(reader):
             for column_index, cell in enumerate(row):
                 column_letter = get_column_letter((column_index + 1)) 
                 ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell
        return ws

    ```

* Now we'll call it in the script.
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

    def save_workbook():
        pass

    src_file = "examp.csv"
    tgt_file = "examp.xlsx"

    reader = create_reader(src_file)
    wb, ws = create_workbook("worksheet_title")

    ws = convert(src_file, tgt_file, ws, reader)

<snip>
    ```
###### save_workbook
* Looking at the save code.

    ```python
    dest_filename = r"{0}".format(tgt_file)

    print "Saving the converted file..."
    wb.save(filename = dest_filename)
    ```
* Use `tgt_file`.
* Pass `wb` as well.
* Return the wb.

    ```python
    def save_workbook(wb, tgt_file):
        dest_filename = r"{0}".format(tgt_file)
        wb.save(filename=dest_filename)
        return wb
    ```

* Now we'll call it in the script.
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
***

[[ Prev | week05_topic01 ]]