## Multi-file programming

> As programs become more involved it will be necessary to separate logic into different files. Python calls them `modules`. Once you break apart the program into modules you need a way to include them in your main or dependent modules. For this use `import`.

###### Using :snake:'s `import`
* import module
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
* import function
    * Instead lest directly import the `hello` function.
    * For this use the `from` keyword.

        ```python
        from hello_world import hello
        dir()
        hello()
        ```
    * When imports complete it is as if the code was written in the current module.

***

## Multi-file programming

> As programs become more involved it will be necessary to separate logic into different files. Python calls them `modules`. Once you break apart the program into modules you need a way to include them in your main or dependent modules. For this use `import`.

###### Using :snake:'s `import`
* import module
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
* import function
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