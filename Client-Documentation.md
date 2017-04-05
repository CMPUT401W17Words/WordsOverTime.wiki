User Manual
==============
In the WordsOverTime website, you search things.

Admin Notes
=============
In order to work upon the WordsOverTime website, you will first need to clone the Git repo.  
```git clone https://github.com/CMPUT401W17Words/WordsOverTime.git```

Next, as this code was built upon Python version 2.7, make sure you have that version installed. Then, in the command line, type:
```virtualenv venv```  
```source venv/bin/activate```  
```pip install -r requirements.txt```  
Note: It may be necessary to run ```pip install --upgrade pip``` in order to install SciPy.

From there, you are ready to work upon the WordsOverTime website. In order to start running it, simply type:
```python manage.py runserver```

And go to http://127.0.0.1:8000/, where the website will be displayed for you.

install python2.7
install gensim
install django
install gnuicorn
install nginx
install mysql + other stuff, option to move where database is saved, my.cnf file, etc
git clone project
python manage.py migrate
python manage.py makemigration
mysql stuff, create users for django
python manage.py generatedatabase