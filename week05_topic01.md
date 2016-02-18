## Converting procedural to OO

> Getting the procedural code from the web to look object oriented takes a series of transformations. Keeping the functionality of the code the same, but changing the structure and layout of the code is referred to as [*refactoring*](https://en.wikipedia.org/wiki/Code_refactoring).

###### Refactoring procedural to OO in steps
* Step 1 make a new class and module and import it.
    1. Navigate to your class folder.
    2. `cd ..` if your in the homework directory.
    3. Create `xlsconv.py`.
    4. Edit xlsconv.py and add a class stub with pass.

        ```python
        class XlsConv(object):
            pass
        ```
    5. Edit csv_to_xlsx.py and import the class.

        ```python
        from xlsconv import XlsConv
        ```
    6. Run a python shell
        * Import the class.
        ```python
        from xlsconv import XlsConv
        ```
        * Make sure it is in your namespace.
        ```bash
        >>> dir()
        ['XlsConv', '__builtins__', '__doc__', '__name__', '__package__']
        ```
* The point of this step is to verify the import wires together before adding complexity.
* Step 2 Move all the logic and external imports to module.
    * Move the following code blocks to the class.
    * Move the imports above the class stub.

        ```python
        import csv
        from openpyxl import Workbook
        from openpyxl.cell import get_column_letter
        import sys
        ```
    * Class Stub

        ```python
        class XlsConv(object):
            pass
        ```
    * Move the logic below the class stub.

        ```python
        dest_filename = r"{0}".format(tgt_file)

        f = open(r'{0}'.format(src_file), 'rU')

        #csv.register_dialect('colons', delimiter=':')

        #reader = csv.reader(f, dialect='colons')
        reader = csv.reader(f)

        wb = Workbook()

        ws = wb.worksheets[0]
        ws.title = "output.xlsx"

        print "The source file is %s" % src_file
        print "The target file is %s" % tgt_file

        print "Begin converting to xlsx..."
        for row_index, row in enumerate(reader):
            for column_index, cell in enumerate(row):
                column_letter = get_column_letter((column_index + 1)) 
                ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell

        print "Saving the converted file..."
        wb.save(filename = dest_filename)
        ```

    * Looking at the steps it seems we need to...
        1. Create a reader.
        2. Create a workbook and worksheet.
        3. Convert the file in a loop.
        4. Save the file.
    * Stubbing out the methods.

        ```python
        def create_reader():
             pass
        ```

        ```python
        def create_workbook():
             pass
        ```

        ```python
        def convert():
             pass
        ```

        ```python
        def save_workbook():
             pass
        ```

* You should wind up with something that looks like...
    * To make it easy to test, we'll hardcode a simple csv file.
    * Save a file like this to `examp.csv`

    ```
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

    def create_reader():
        pass

    def create_workbook():
        pass

    def convert():
        pass

    def save_workbook():
        pass

    src_file = "examp.csv"
    tgt_file = "examp.xlsx"

    dest_filename = r"{0}".format(tgt_file)

    f = open(r'{0}'.format(src_file), 'rU')

    #csv.register_dialect('colons', delimiter=':')

    #reader = csv.reader(f, dialect='colons')
    reader = csv.reader(f)

    wb = Workbook()

    ws = wb.worksheets[0]
    ws.title = "output.xlsx"

    print "The source file is %s" % src_file
    print "The target file is %s" % tgt_file

    print "Begin converting to xlsx..."
    for row_index, row in enumerate(reader):
        for column_index, cell in enumerate(row):
            column_letter = get_column_letter((column_index + 1)) 
            ws.cell('%s%s'%(column_letter, (row_index + 1))).value = cell

    print "Saving the converted file..."
    wb.save(filename = dest_filename)
    ```

* Run it again.
* Nothing should break.
* Its important to keep running everything to make sure you are still *green*.

***

[[ Next | week05_topic02 ]]