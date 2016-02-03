### Adding a method
* From your FirstClass, lets add a method.
* Pick another thing you'd like to see your class do.
* Think about whether you need a new `attribute` to achieve the goal.
* Add an `__init__` parameter if necessary.
* Write the new method.

```python
class ExampleMethod(object):
    def __init__(self, rocking_param):
        self._rocking_param = rocking_param
    def __str__(self):
        return self.__class__.__name__
    def rocking_method(self, method_rocking_param):
        return self.__str__() + " " + self._rocking_param + " " + method_rocking_param
```

* If you want to use a print idea, you can morph the above block.

***

[[ Prev | week03_topic01 ]] | [[ Next | week03_topic03 ]]
