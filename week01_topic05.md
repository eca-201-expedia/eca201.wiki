### Homework
* [Census](https://www.census.gov/econ/cbp/download/) - Complete County File
* [Consumer Complaints](https://data.consumerfinance.gov/api/views/s6ew-h6mp/rows.csv?accessType=DOWNLOAD)
* [College Score Card](https://s3.amazonaws.com/ed-college-choice-public/CollegeScorecard_Raw_Data.zip)
* [Population by Country](http://en.openei.org/doe-opendata/dataset/a7fea769-691d-4536-8ed3-471e993a2445/resource/86c50aa8-e40f-4859-b52e-29bb10166456/download/populationbycountry19802010millions.csv)

1. Create a new working directory.
2. Create a new virtualenv. **Don't forget to source the env!**
3. Pip install openpyxl.
4. Download the 'Population by Country' as a local csv.
5. Create a python file containing the csv to xlsx converter in this [stackoverflow](http://stackoverflow.com/questions/12976378/openpyxl-convert-csv-to-excel).
6. Modify the code to convert the 'Population by Country'.
   * replace the line 
```f = open(r'C:\Users\Asus\Desktop\herp.csv')```
   * with 
```f = open(r'C:\Users\Asus\Desktop\herp.csv', 'rU')```
   * because of [new-line character seen in unquoted field](http://stackoverflow.com/questions/6726953/open-the-file-in-universal-newline-mode-using-csv-module-django).

      ```
      (mschober)-(jobs:0)-(~/Documents/git/classes/eca201/eca201/week1/homework)
      (! 1136)-> python csv_to_xlsx.py populationbycountry19802010millions.csv populationbycountry19802010millions.xlsx
      The source file is populationbycountry19802010millions.csv
      The target file is populationbycountry19802010millions.xlsx
      Begin converting to xlsx...
      Traceback (most recent call last):
        File "csv_to_xlsx.py", line 27, in <module>
          for row_index, row in enumerate(reader):
      _csv.Error: new-line character seen in unquoted field - do you need to open the file in universal-newline mode?
      ```
7. Convert the csv to xlsx and email to mschober@expedia.com.
   * subject: [eca201] - week1 homework

---

### Example Run
   ```
   (env)
   (mschober)-(jobs:0)-(~/Documents/git/classes/eca201/eca201/week1/homework)
   (! 1137)-> vim csv_to_xlsx.py
   (env)
   (mschober)-(jobs:0)-(~/Documents/git/classes/eca201/eca201/week1/homework)
   (! 1138)-> python csv_to_xlsx.py populationbycountry19802010millions.csv populationbycountry19802010millions.xlsx
   The source file is populationbycountry19802010millions.csv
   The target file is populationbycountry19802010millions.xlsx
   Begin converting to xlsx...
   Saving the converted file...
   Success!
   ```
***

[[ Prev | week01_topic04 ]] | [[ Top | week01_topic05 ]] | [[ Next | week01_topic06 ]]

[[ Home | week01 ]]
