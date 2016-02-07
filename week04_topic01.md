## Multi-file programming

> As programs become more involved it will be necessary to separate logic into different files. Python calls them `modules`. Once you break apart the program into modules you need a way to include them in your main or dependent modules. For this python uses `import`.

###### Using :snake:'s `import`
* import function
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
* Instead lest directly import the `hello` function.
* For this use the `from` keyword.

    ```python
    from hello_world import hello
    dir()
    hello()
    ```

```bash
python
```

* Use the
    * `class` keyword.
    * Use a `__repr__` or `__str__` to make it printable.
    * Have it print the name of the class.
    * Use [CamelCaseForObjects](https://www.python.org/dev/peps/pep-0008/#class-names) when naming the class.
    * Instantiate the class.
    * Print it.
* Attributes and behavior working together is what makes classes useful.
* In the case of the new class you just created
    * the class name was acting like an attribute.
    * The default print method was the behavior.
* To gain more flexibility lets change the attributes and behavior.

***

[[ Next | week04_topic02 ]]