### Classes help build reusable blocks
* An empty body isn't real exciting for a new class, but its nice to [*stub in*](https://en.wikipedia.org/wiki/Method_stub) a new idea and keep the code runnable.
* Before entering the brave new world of writing your own custom classes, take a look at some default behavior.
* The following block of code introduces the idea of *private* methods and variables. eg, [ __underbar_underbar ](https://docs.python.org/2/tutorial/classes.html#private-variables-and-class-local-references)
* copy/paste the code block into a python shell.

```python
class HelloToStringInheritance(object):
    def __str__(self):
        """
        Underbar underbar methods (__methodname) are a convention for methods
        belonging to a class. Some class methods are inherited from the parent
        type Object. They usually have __inherited__. You can see the parent 
        hierarchy by doing ObjectType.__bases__
        eg
        HelloToStringInheritance.__bases__
        
        This class inherits from the simple type object. 
        Objec has a private method __str__ which can be overridden
        to define how the object is printed.
        """
        return self.__class__.__name__ + " added in __str__"
    def __repr__(self):
        """
        The __str__ method is using the classname as the string to return when printing.
        What is __repr__ for then? Python does something different when you let the 
        interpreter inspect and display a variable without a print statement explicitly. 
        This is the representation of the object and calls the __repr__ method. By having
        __repr__ delegate to __str__ both styles will print the same thing.
        """
        return self.__str__() + " added in __repr__" 
```

:warning: **Disclaimer**,  I would recommend using newlines `'\n'` for new methods, and so would the python community based on the [style guide](https://www.python.org/dev/peps/pep-0008/), but pasting from here to there can break the tabs so I didn't.
* Run `help(HelloToStringInheritance)` to see the help page.
* Now take a moment to reflect on what the `__str__` and `__repr__` docstrings are explaining.
* And remember `__str__`
    * executes when a print statment is used.
* And `__repr__` happens
    * when the interpreter sees a variable standing alone.


***

[[ Prev | week02_topic02 ]] | [[ Top | week02_topic03 ]] | [[ Next | week02_topic04 ]]

[[Home | week02 | Home ]]