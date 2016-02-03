## :mortar_board: about_classes

* Classes Koans

```python
test_all_objects_support_str_and_repr
test_args_must_match_init
test_classes_have_docstrings
test_creating_properties_with_decorators_is_slightly_easier
test_different_objects_have_different_instance_variables
test_init_method_is_the_constructor
test_init_provides_initial_values_for_instance_variables
test_inside_a_method_self_refers_to_the_containing_object
test_instances_of_classes_can_be_created_adding_parentheses
test_private_attributes_are_not_really_private
test_repr_provides_a_more_complete_string_version
test_str_is_used_explicitly_in_string_interpolation
test_str_provides_a_string_version_of_the_object
test_that_name_can_be_read_as_a_property
test_you_can_also_access_the_value_out_using_getattr_and_dict
```

* Starting on this koan

```python
    def test_classes_have_docstrings(self):
        self.assertMatch(__, self.Dog.__doc__)
```

* You get to see the new assert method `assertMatch`.
* This does partial string matching.
* Put some subset of the string in.

* Decorators use the `@` symbol to enhance the functionality of a method.
* Don't stress about the behind the scenes magic of these decorators for the `name` attribute on `fido`.
* Just focus on what the result is when working with `fido`.

```python
class Dog4(object):
    def __init__(self):
        self._name = None

    @property
    def name(self):
        return self._name

    @name.setter
    def name(self, a_name):
        self._name = a_name

def test_creating_properties_with_decorators_is_slightly_easier(self):
    fido = self.Dog4()

    fido.name = "Fido"
    self.assertEqual(__, fido.name)
```

* Stare at this class for a minute.
* In particular track down where there is `_` and where there isn't.

* Here is a fun one.
* It introduces the new assert style `assertRaises`.
* Exceptions in python are types, this assert expects the class definition to compare.
* So don't convert it to a string using quotes, just use the CamelCase class name of the exception type.
```python
class Dog5(object):
    def __init__(self, initial_name):
        self._name = initial_name

    @property
    def name(self):
        return self._name

def test_init_provides_initial_values_for_instance_variables(self):
    fido = self.Dog5("Fido")
    self.assertEqual(__, fido.name)

def test_args_must_match_init(self):
    self.assertRaises(___, self.Dog5)  # Evaluates self.Dog5()

    # THINK ABOUT IT:
    # Why is this so?
```

* Ignore the `__str__` method for the first assert (test_inside_a_method_self_refers_to_the_containing_object).
* If `self` is getting returned what local variable can you use to compare self to?

```python
class Dog6(object):
    def __init__(self, initial_name):
        self._name = initial_name

    def get_self(self):
        return self

    def __str__(self):
        #   
        # Implement this!
        #   
        return __

    def __repr__(self):
        return "<Dog named '" + self._name + "'>"

def test_inside_a_method_self_refers_to_the_containing_object(self):
    fido = self.Dog6("Fido")

    self.assertEqual(__, fido.get_self())  # Not a string!

def test_str_provides_a_string_version_of_the_object(self):
    fido = self.Dog6("Fido")
    self.assertEqual("Fido", str(fido))

def test_str_is_used_explicitly_in_string_interpolation(self):
    fido = self.Dog6("Fido")
    self.assertEqual(__, "My dog is " + str(fido))

def test_repr_provides_a_more_complete_string_version(self):
    fido = self.Dog6("Fido")
    self.assertEqual(__, repr(fido))
```

* Now implement the string part (test_str_provides_a_string_version_of_the_object)

[[ Prev | week03_topic07 ]] | [[ Next | week03_topic09 ]]