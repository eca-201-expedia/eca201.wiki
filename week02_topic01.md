### Hello Object World
* In the canonical "Hello World!" tradition, lets see our first class...
* copy/paste the code block below into a python shell.
[inherit from object]: http://stackoverflow.com/questions/4015417/python-class-inherits-object

```python
class HelloObjectWorld(object):
    """
    This is a docstring. It tells you all about the class.
    In an interactive shell you can see this help text in a nice format by doing
    help(<object>)
    eg
    help(HelloWorldEmpty)
    or
    hi = HelloWorldEmpty()
    help(hi)
    """
    pass
```

* If you got back to the `>>>` the paste went well!
* You can see the result of building this class in the variable space.
* Run `dir()` in the shell.
* You'll see a listing of the current *namespace*.

```python
>>> dir()
['HelloObjectWorld', '__builtins__', '__doc__', '__name__', '__package__']
```

* The class is now visible.
* Before diving into creating an *instance* of the class commonly referred to as an *object*, look at the *multiline* string in the class.
* Using the `help()` function you see the help page for that object.
* Give it a try, you'll see why [*docstrings*](https://www.python.org/dev/peps/pep-0257/#what-is-a-docstring) are handy.

***

[[ Top | week02_topic01 ]] | [[ Next | week02_topic02 ]]

[[ Home | week02 ]]
