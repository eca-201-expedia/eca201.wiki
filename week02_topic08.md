### Setting up python koans
* Follow the instructions from [python koans](https://github.com/gregmalcolm/python_koans#python-koans)
    * Complete sections:
        * [Downloading Python Koans](https://github.com/gregmalcolm/python_koans#downloading-python-koans)
        * [Insalling Python Koans](https://github.com/gregmalcolm/python_koans#installing-python-koans)
        * [Getting Started](https://github.com/gregmalcolm/python_koans#getting-started)
* [Sniffer](https://github.com/gregmalcolm/python_koans#sniffer-support) is **optional**
* During 201 we'll try to get through all twenty level 2 koans.
* Next week we are going to cover the fisrt seven bolded ones.
  * suite.addTests(loader.loadTestsFromTestCase(**AboutClasses**))
  * suite.addTests(loader.loadTestsFromTestCase(**AboutNewStyleClasses**))
  * suite.addTests(loader.loadTestsFromTestCase(**AboutWithStatements**))
  * suite.addTests(loader.loadTestsFromTestCase(**AboutMonkeyPatching**))
  * suite.addTests(loader.loadTestsFromTestCase(**AboutDiceProject**))
  * suite.addTests(loader.loadTestsFromTestCase(**AboutMethodBindings**))
  * suite.addTests(loader.loadTestsFromTestCase(AboutDecoratingWithFunctions))
  * suite.addTests(loader.loadTestsFromTestCase(AboutDecoratingWithClasses))
  * suite.addTests(loader.loadTestsFromTestCase(AboutInheritance))
  * suite.addTests(loader.loadTestsFromTestCase(AboutMultipleInheritance))
  * suite.addTests(loader.loadTestsFromTestCase(AboutScope))
  * suite.addTests(loader.loadTestsFromTestCase(AboutModules))
  * suite.addTests(loader.loadTestsFromTestCase(AboutPackages))
  * suite.addTests(loader.loadTestsFromTestCase(AboutClassAttributes))
  * suite.addTests(loader.loadTestsFromTestCase(AboutAttributeAccess))
  * suite.addTests(loader.loadTestsFromTestCase(AboutDeletingObjects))
  * suite.addTests(loader.loadTestsFromTestCase(AboutProxyObjectProject))
  * suite.addTests(loader.loadTestsFromTestCase(TelevisionTest))
  * suite.addTests(loader.loadTestsFromTestCase(AboutExtraCredit))
  * suite.addTests(loader.loadTestsFromTestCase(AboutRegex))

Have to 

```bash
grep -l -f grepfile * 2> /dev/null | xargs rm
```

```bash
diff --git a/python2/runner/path_to_enlightenment.py b/python2/runner/path_to_enlightenment.py
index a81faa4..b10e49f 100644
--- a/python2/runner/path_to_enlightenment.py
+++ b/python2/runner/path_to_enlightenment.py
@@ -5,26 +5,6 @@
 
 import unittest
 
-from koans.about_asserts import AboutAsserts
-from koans.about_strings import AboutStrings
-from koans.about_none import AboutNone
-from koans.about_lists import AboutLists
-from koans.about_list_assignments import AboutListAssignments
-from koans.about_dictionaries import AboutDictionaries
-from koans.about_string_manipulation import AboutStringManipulation
-from koans.about_tuples import AboutTuples
-from koans.about_methods import AboutMethods
-from koans.about_control_statements import AboutControlStatements
-from koans.about_true_and_false import AboutTrueAndFalse
-from koans.about_sets import AboutSets
-from koans.about_triangle_project import AboutTriangleProject
-from koans.about_exceptions import AboutExceptions
-from koans.about_triangle_project2 import AboutTriangleProject2
-from koans.about_iteration import AboutIteration
-from koans.about_comprehension import AboutComprehension
-from koans.about_generators import AboutGenerators
-from koans.about_lambdas import AboutLambdas
-from koans.about_scoring_project import AboutScoringProject
 from koans.about_classes import AboutClasses
 from koans.about_new_style_classes import AboutNewStyleClasses
 from koans.about_with_statements import AboutWithStatements
@@ -49,26 +29,6 @@ def koans():
     loader = unittest.TestLoader()
     suite = unittest.TestSuite()
     loader.sortTestMethodsUsing = None
-    suite.addTests(loader.loadTestsFromTestCase(AboutAsserts))
-    suite.addTests(loader.loadTestsFromTestCase(AboutStrings))
-    suite.addTests(loader.loadTestsFromTestCase(AboutNone))
-    suite.addTests(loader.loadTestsFromTestCase(AboutLists))
-    suite.addTests(loader.loadTestsFromTestCase(AboutListAssignments))
-    suite.addTests(loader.loadTestsFromTestCase(AboutDictionaries))
-    suite.addTests(loader.loadTestsFromTestCase(AboutStringManipulation))
-    suite.addTests(loader.loadTestsFromTestCase(AboutTuples))
-    suite.addTests(loader.loadTestsFromTestCase(AboutMethods))
-    suite.addTests(loader.loadTestsFromTestCase(AboutControlStatements))
-    suite.addTests(loader.loadTestsFromTestCase(AboutTrueAndFalse))
-    suite.addTests(loader.loadTestsFromTestCase(AboutSets))
-    suite.addTests(loader.loadTestsFromTestCase(AboutTriangleProject))
-    suite.addTests(loader.loadTestsFromTestCase(AboutExceptions))
-    suite.addTests(loader.loadTestsFromTestCase(AboutTriangleProject2))
-    suite.addTests(loader.loadTestsFromTestCase(AboutIteration))
-    suite.addTests(loader.loadTestsFromTestCase(AboutComprehension))
-    suite.addTests(loader.loadTestsFromTestCase(AboutGenerators))
-    suite.addTests(loader.loadTestsFromTestCase(AboutLambdas))
-    suite.addTests(loader.loadTestsFromTestCase(AboutScoringProject))
     suite.addTests(loader.loadTestsFromTestCase(AboutClasses))
     suite.addTests(loader.loadTestsFromTestCase(AboutNewStyleClasses))
     suite.addTests(loader.loadTestsFromTestCase(AboutWithStatements))
```

***

[[ Prev | week02_topic07 ]] | [[ Top | week02_topic08 ]] | [[ Next | week02_topic09 ]]

[[Home | week06 ]]