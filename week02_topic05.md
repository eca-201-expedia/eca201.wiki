### Introducing __init__, self, and methods

* `__init__`
    * a private method inherited from object that sets class attributes.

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
        return "My name is " + #fixme
```

```python
me = Employee("Michael")
```

* The `def` keyword has a similar purpose to the `class` keyword.
    * It creates a local namespace for a function.
* All class methods have an explicit `self` parameter.
    * The `self` parameter is used when referring to members (methods/attributes) of the class.
* `methods` are subroutines that are used to actuate behavior for the class and its instances.
* copy/paste the ExtendingToString class into a new `module`.
    * `modules` are pythons way of describing a .py file (pronounced dot-pie or just pie file).
* Try to figure out how to add the print_param to the default print behavior.

***

[[ Prev | week02_topic04 ]] | [[ Top | week02_topic05 ]] | [[ Next | week02_topic06 ]]

[[Home | week07 ]]