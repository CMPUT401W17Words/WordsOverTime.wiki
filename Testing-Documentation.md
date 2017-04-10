Note: For running all the tests, the main tests involving the Django functions and database can be run using  
```python manage.py test```

To see the test cases and traceability matrix for both the UI testing and function testing checkout:  
[Test Cases](https://github.com/CMPUT401W17Words/WordsOverTime/blob/master/pictures/TestCases.pdf)  
[Traceability Matrix](https://github.com/CMPUT401W17Words/WordsOverTime/blob/master/pictures/Traceability Matrix.pdf)  

Selenium/UI Testing
==================
In order to run tests for Selenium, run:  
```python manage.py test /words/tests```

Function Testing
===================
In order to run tests for the Django functions, run:  
```python manage.py test words```

User Stories Not Tested
==================
We failed to test the following stories:
* Storing a corpus into the database