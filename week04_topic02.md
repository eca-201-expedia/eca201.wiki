## Breaking back into openpyxl

###### Beginning with an exercise
1. Navigate to your class folder.
2. Start your virtualenv.
    1. `source venv/bin/activate` or `venv\Scripts\activate`
3. Download [homework.zip](https://github.com/mschober/eca201/raw/master/week4/homework.zip).
4. Extract in the class folder.
5. `cd homework`
3. Open `csv_to_xlsx.py` and `xlsconv.py` with notepad++ or another editor.

* Remember from [week01]() we imported csv files with.

###### csv_to_xlsx.py
```python
import csv
from openpyxl import Workbook
from openpyxl.cell import get_column_letter
import sys

src_file = sys.argv[1]
tgt_file = sys.argv[2]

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

print "Success!"
```

* Also from week 1 we learned about programming paradigms.
* The first solution was a `procedural` approach.
    * This means start at the top of the file.
    * Run each line till you get to the bottom.
* How can we transform the internet solution into an `object oriented` approach?
* Lets start by dusting off all the OOP skills we've gained up to this point by completing the excercise.

###### Fill in all the `#fixmes` and run `csv_to_xlsx.py` to convert a csv to xlsx.

###### csv_to_xlsx.py
```python
import sys
#importme
src_file = sys.argv[1]
tgt_file = sys.argv[2]

#createme
#callme

print "Success!"
```

###### xlsconv.py
```python
import csv
from openpyxl import Workbook
from openpyxl.cell import get_column_letter

class XlsConv:

    def __init__(self, src_file, tgt_file, title="output.xlsx"):
        self.src_file = src_file
        self.tgt_file = tgt_file
        self.wb = #fixme
        self.ws = #fixme
        self.ws.title = #fixme
        self.reader = self.make_reader(src_file)

    def make_reader(self, src_file):
        #implementme


    def save_file(self, tgt_file, wb):
        #implementme


    def convert(self):
        print "The source file is %s" % #fixme
        print "The target file is %s" % #fixme

        print "Begin converting to xlsx..."
        #implementme

        print "Saving the converted file..."
        self.save_file(#fixme)
```

###### Part 1: fix up script module
1. Implement the import of the class from xlsconv.py in csv_to_xlsx.py
2. Create a new instance of XlsConv passing in the required args.
3. Make a call to `convert` on the new instance.

###### Part 2: fix up class module, its now a **library**
1. Create a workbook.
2. Get the first worksheet from the workbook.
3. Set the title.
4. cp/pst the reader code to the reader function.
5. Fix parameters.
6. cp/pst the save code to the save function.
7. Fix parameters.
8. cp/pst the foo loop to the into the convert function.
9. Fix Parameters.

---

* Start testing and verify the fixes.
* Since we hacked the thing to pieces then glued it back together, it may be bug squashing.
* At this level for a small script thats ok!
* This exercise represents the end goal for our refactor to an OO style. 
* We'll go back in time now and transform the original code to this.

***

[[ Prev | week04_topic01 ]] | [[ Next | week04_topic03 ]]