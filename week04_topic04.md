## Implementing

###### create_reader
* Looking at the reader code.

    ```python
    src_file = sys.argv[1]

    f = open(r'{0}'.format(src_file), 'rU')
    reader = csv.reader(f)
    ```
* It looks like the method should roughly take a `src_file` and return a `reader`.

    ```python
    def create_reader(src_file):
        f = open(r'{0}'.format(src_file), 'rU')
        return csv.reader(f)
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
  
***

[[ Prev | week04_topic03 ]] | [[ Next | week04_topic05 ]]