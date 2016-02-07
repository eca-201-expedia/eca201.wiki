## Converting procedural to OO

> Getting the procedural code from the web to look object oriented takes a series of transformations. Keeping the functionality of the code the same, but changing the structure and layout of the code is referred to as [*refactoring*](https://en.wikipedia.org/wiki/Code_refactoring).

###### Refactoring procedural to OO in steps
* Step 1
    1. Navigate to your class folder.
    2. Create a `hello_world.py`.
    3. Make a hello function in the file.

        ```python
        def hello():
            print "Hello world!"
        ```
    4. Now start a python shell.
    5. `import` the `hello_world` module.

        ```python
        import hello_world
        dir(hello_world)
        hello_world.hello()
        ```
    * In this case the hello_world module was imported.
    * You have to specify the module.function in this case.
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