### Introducing __init__, self, and methods

* `__init__`
    * a private method inherited from object that sets class attributes

```python
class Example:
    def __init__(self, print_param):
        self.print_param = print_param
```

* the `def` keyword has a similar purpose to the `class` keyword
    * it creates a local namespace for a function

* all class methods have an explicit `self` parameter
    * the `self` parameter is used when referring to members (methods/attributes) of the class

* methods are subroutines that are used to actuate behavior for the class and its instances

***

[[ Prev | week02_topic06 ]] | [[ Top | week02_topic07 ]] | [[ Next | week02_topic08 ]]

[[Home | week07 ]]