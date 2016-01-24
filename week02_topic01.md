### Hello Object World
* In the canonical "Hello World!" tradition, lets see our first class...
* copy/paste the code block below into a python shell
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

* if you got back to the `>>>` the paste went well!
* you can see the result of building this class in the variable space
* run `dir()` in the shell
* you'll see a listing of the current *namespace*

```python
>>> dir()
['HelloObjectWorld', '__builtins__', '__doc__', '__name__', '__package__']
```

* the class is now visible
* before diving into creating an *instance* of the class commonly referred to as an *object*, look at the *multiline* string in the class
* using the `help()` function you see the help page for that object
* give it a try, you'll see why [*docstrings*](https://www.python.org/dev/peps/pep-0257/#what-is-a-docstring) are handy

***

[[ Top | week02_topic01 ]] | [[ Next | week02_topic02 ]]

[[Home | week02 | Home ]]