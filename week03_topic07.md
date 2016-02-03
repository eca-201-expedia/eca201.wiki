## :hammer: about_asserts

> Test-driven development (TDD) is a software development process that relies on the repetition of a very short development cycle: first the developer writes an (initially failing) automated test case that defines a desired improvement or new function, then produces the minimum amount of code to pass that test, and finally refactors the new code to acceptable standards. Kent Beck, who is credited with having developed or 'rediscovered'[1] the technique, stated in 2003 that TDD encourages simple designs and inspires confidence.[2]

> Test-driven development is related to the test-first programming concepts of extreme programming, begun in 1999,[3] but more recently has created more general interest in its own right. [[wikipedia](https://en.wikipedia.org/wiki/Test-driven_development)]

* TDD is worth plugging this early in the game. 
* All the exercises in `python_koans` use unit tests.
* An assert is a way to expect a result based on a given code function/method.

```python
test_a_better_way_of_asserting_equality
test_assert_equality
test_assert_truth
test_assert_with_message
test_fill_in_values
test_that_sometimes_we_need_to_know_the_class_type
test_that_unittest_asserts_work_the_same_way_as_python_asserts
```

* Starting on this koan

```python
test_use_single_quotes_to_create_string_with_double_quotes
```

* The objective is to type out the string to see in action how string escaping works.
* So type it!
* *Don't* cheat on the typing with cp/paste. :smile: 

* For this one

```python
test_use_backslash_at_the_end_of_a_line_to_continue_onto_the_next_line
```

* Start an interactive python interpretive shell.
* Create the string variable.
* Run the len method on it to see what happens.

```bash
python
```

* Guess how many characters there are, then run it.

```python
string = "abc\n\
def"
len(string)
```

* If you calculated correctly, pat yourself on the back.
* If not, lets break it down.
    * 3 for "abc"
    * 1 for "\n"
    * 3 for "def"
    * 0 for "\"



[[ Prev | week03_topic06 ]] | [[ Next | week03_topic09 ]]