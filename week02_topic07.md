### Adding a method
* From your FirstClass, lets add a method.
* Pick another thing you'd like to see your class do.
* Think about whether you need a new `attribute` to achieve the goal.
* Add an `__init__` parameter if necessary.
* Write the new method.

```python
class ExampleMethod(object):
    def __init__(self, rockin_param):
        self._rockin_param = rockin_param

    def __str__(self):
        return self.__class__.__name__

    def rocking_method(self, method_rockin_param):
        return self.__str__ + " " + self.rockin_param + " " + method_rockin_param
```

* If you want to use a print idea, you can morph the above block.

***

[[ Prev | week02_topic06 ]] | [[ Top | week02_topic07 ]] | [[ Next | week02_topic08 ]]

[[Home | week02 ]]