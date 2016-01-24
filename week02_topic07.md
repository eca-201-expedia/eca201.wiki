### Introducing __init__, self, and methods

* `__init__`
    * a private method inherited from object that sets class attributes

```python
class Employee:
    def __init__(self, name):
        """
        The name parameter gets assigned a value during instantiation.
        eg
        Employee("a name")
        """
        self._name = name

    def __str__(self):
        return "My name is %s" + #fixme
```

```python
me = Employee("Michael")
```

* the `def` keyword has a similar purpose to the `class` keyword
    * it creates a local namespace for a function
* all class methods have an explicit `self` parameter
    * the `self` parameter is used when referring to members (methods/attributes) of the class
* `methods` are subroutines that are used to actuate behavior for the class and its instances
* copy/paste the ExtendingToString class into a new `module`
    * `modules` are pythons way of describing a .py file (pronounced dot-pie or just pie file)
* try to figure out how to add the print_param to the default print behavior

***

[[ Prev | week02_topic06 ]] | [[ Top | week02_topic07 ]] | [[ Next | week02_topic08 ]]

[[Home | week07 ]]