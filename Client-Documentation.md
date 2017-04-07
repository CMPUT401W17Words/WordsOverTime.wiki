User Manual
==============
In the WordsOverTime website, you are able to use an easy-to-use user interface to create queries that search a database containing several thousand documents and a dictionary of words containing their valence, arousal, etc. and pull the results for you.

To use the website, you scroll down to the analysis section. You input some words for at least one of seven subcategories. Once your process has begin, all you need to do is just wait. Since it will take awhile for the query to finish, your results will be e-mailed to you.

Some of the highlighted features include:
* Selecting a starting date and an ending date for the range of documents to search over
* Selecting when to split the dates (either year, month or week)
* Being able to input a properly formatted text file for N-Neighbours, Cosine Distance, Pairwise Probabilities, Word Frequency and Relative Word Frequency
* Being able to get the N-closest related neighbours of a word (how are they close?)
* Being able to get the Cosine distance of a pair of words
* Being able to get the TF/IDF of a word
* Being able to get the word frequency and relative word frequency of a word
* Being able to view a graph of the results
* Being able to get the results via e-mail and viewing them on the provided links
* Being able to receive matrices of the results where appropriate

Admin Notes
=============
Note that we assume you are working off a Linux machine. If you aren't then these steps may be different for you.

In order to work upon the WordsOverTime website, you will first need to clone the Git repo.  
```git clone https://github.com/CMPUT401W17Words/WordsOverTime.git```

Next, as this code was built upon Python version 2.7, make sure you have that version installed. If you don't, run:
```sudo install python2.7```

As well, make sure the following programs are installed:  
```sudo install nginx```
```sudo install mysql```

Then, go to the directory where the cloned WordsOverTime folder is and in the command line, type:  
```virtualenv venv```  
```source venv/bin/activate```  
```pip install --upgrade pip```  
```pip install -r requirements.txt```  

Next, we need to configure MySQL to contain our WordsOverTime database.

To contain the projectuser as defined in settings.py (necessary for running our tests):  
```mysql -u root -p```  
```(your password)```  
```CREATE USER projectuser@localhost IDENTIFIED BY '12345';```  
```grant all privileges on *.* to projectuser@localhost with grant option;```  

From there, you are ready to work upon the WordsOverTime website. In order to start running it, type:
```python manage.py makemigrations```
```python manage.py migrate```
```python manage.py generateddatabase```
```python manage.py runserver```

And go to http://127.0.0.1:8000/, where the website will be displayed for you.

In order to run the Selenium tests, you must download GeckoDriver from https://github.com/mozilla/geckodriver/releases . After extracting it, move the binary file to ```/usr/local/bin``` and run ```chmod +x geckodriver``` on it.

install mysql + other stuff, option to move where database is saved, my.cnf file, etc
mysql stuff, create users for django