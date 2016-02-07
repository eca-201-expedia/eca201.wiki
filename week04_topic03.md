## Converting procedural to OO

> Getting the procedural code from the web to look object oriented takes a series of transformations. Keeping the functionality of the code the same, but changing the structure and layout of the code is referred to as [*refactoring*](https://en.wikipedia.org/wiki/Code_refactoring).

###### Refactoring procedural to OO in steps
* Step 1 make a new class and module and import it.
    1. Navigate to your class folder.
    2. Create `xlsconv.py`.
    3. Edit xlsconv.py and add a class stub with pass.

        ```python
        class XlsConv(object):
            pass
        ```
    4. Edit csv_to_xlsx.py and import the class.

        ```python
        from xlsconv import XlsConv
        ```
    5. Run the class and double check nothing broke.

        ```bash
        python csv_to_xlsx.py src_file.csv src_file.xlsx
        ```
* Step 2
    * Instead lest directly import the `hello` function.
    * For this use the `from` keyword.

        ```python
        from hello_world import hello
        dir()
        hello()
        ```
    * When imports complete it is as if the code was written in the current module.

***

[[ Prev | week04_topic02 ]] | [[ Next | week04_topic04 ]]