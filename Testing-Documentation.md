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
* Visual Representation of Data Split by Time

User Stories Not Tested
==================
We failed to test the following user stories:
* Corpus Split by Location (never implemented that feature in final product)
* Visual Representation of Data Split by Location (never implemented that feature in final product)