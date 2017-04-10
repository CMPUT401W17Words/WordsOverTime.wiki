All tests are automated. For running all the tests, the main tests involving the Django functions and UI can be run using  
```python manage.py test```

To see the test cases and traceability matrix for both the UI testing and function testing checkout:  
[Test Cases](https://github.com/CMPUT401W17Words/WordsOverTime/blob/master/pdfs/TestCases.pdf)  
[Traceability Matrix](https://github.com/CMPUT401W17Words/WordsOverTime/blob/master/pdfs/TraceabilityMatrix.pdf)  

Selenium/UI Testing
==================
In order to run tests for Selenium, run:  
```python manage.py test /words/tests```

Function Testing
===================
In order to run tests for the Django functions, run:  
```python manage.py test words```

User Stories Tested But Not Automated
==================
We tested the following user stories, but we could not automate them:
* Storing a corpus into the database
   - Main way to test it is to first look at the table created by the database to make sure the table columns are all correct
   - Then the next test for it is to see if the count of rows in articles_can matches the amount of rows put into the database
* Visual Representation of Data Split by Time
   - Main way to test it is to take a simple data set, create a graph out of it manually then compare that to the gotten graph

User Stories Not Tested
==================
We failed to test the following user stories:
* Corpus Split by Location (never implemented that feature in final product)
* Visual Representation of Data Split by Location (never implemented that feature in final product)