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
```sudo apt-get update```
```sudo apt-get install python2.7```

As well, make sure the following programs are installed:  
```sudo apt-get install nginx```
```sudo apt install virtualenv```
```sudo apt install python-pip```
```sudo apt-get install libmysqlclient-dev```
```sudo apt-get install mysql-server```
Mysql will ask you to choose a password. 
Please do not lose this password, as you will need it later.


Then, go to the directory WordsOverTime and in the command line, type:  
#```virtualenv venv```  
#```source venv/bin/activate```  
```pip install --upgrade pip```  
```pip install -r requirements.txt```  

Next, we need to configure MySQL to contain our WordsOverTime database.

To contain the projectuser as defined in WordsOverTime/mysite/settings.py (necessary for running our tests):
So long as it matches in settings.py, you can choose whatever username/password you like
```mysql -u root -p```  
```(your password)```  
```CREATE USER projectuser@localhost IDENTIFIED BY '12345';```  
```grant all privileges on *.* to projectuser@localhost with grant option;```  
```quit;```

Here you may want to edit mysql's config file, usually found at one of: 
/etc/my.cnf
/etc/mysql/my.cnf
$MYSQL_HOME/my.cnf

The version we used is below, but WILL need to be modified to your particular setup
Before making changes to this file, run 
```service mysql stop```

```#############################################```
```#```
```# The MySQL database server configuration file.```
```#```
```# You can copy this to one of:```
```# - "/etc/mysql/my.cnf" to set global options,```
```# - "~/.my.cnf" to set user-specific options.```
```# ```
```# One can use all long options that the program supports.```
```# Run program with --help to get a list of available options and with```
```# --print-defaults to see which it would actually understand and use. ```
```# ```
```# For explanations see```
```# http://dev.mysql.com/doc/mysql/en/server-system-variables.html```
``` ```
```#```
```# * IMPORTANT: Additional settings that can override those from this file!```
```#   The files must end with '.cnf', otherwise they'll be ignored.```
```#```
``` ```
```!includedir /etc/mysql/conf.d/```
```!includedir /etc/mysql/mysql.conf.d/```
``` ```
```[mysqld]
```#buffer_pool_size is how much ram you're willing to give mysql. on dedicated machines this should be ~75% of total system ram```
```innodb_buffer_pool_size = 6000M```
```#log_file_size is just that. how much stuff it remembers. should be 20% of buffer pool```
```innodb_log_file_size = 1500M```
```#How big of a packet can be sent. Some queries in this system may send very large packets. This may need to be raised in the future.```
```max_allowed_packet = 64M```
``` ```
```#the following five options will greatly increase speed of database entry, but should be disabled during normal use```
```innodb_doublewrite = 0```
```skip-log-bin```
```skip-sync_binlog```
```innodb_support_xa = 0```
```innodb_flush_log_at_trx_commit = 2 ```
``` ```
```#These four determine how long mysql will wait for another command. We raised them to compensate for long queries```
```wait_timeout = 28800```
```interactive_timeout = 28800```
```connect-timeout= 31536000```
```net_write_timeout = 28800 ```
``` ```
```#############################################```

In addition, if you wish to store the database in a different drive you may wish to edit /etc/mysql/mysql.conf.d/mysqld.cnf
http://stackoverflow.com/questions/1795176/how-to-change-mysql-data-directory has a good guide on the proccess.

after editing mysql config files, run:
```sudo /etc/init.d/mysql restart```

From there, you are ready to work upon the WordsOverTime website. In order to start running it, type:
```python manage.py makemigrations```
```python manage.py makemigrations words```
```python manage.py migrate```
```python manage.py generateddatabase```
```python manage.py runserver```

And go to http://127.0.0.1:8000/, where the website will be displayed for you.

In order to run the Selenium tests, you must download GeckoDriver from https://github.com/mozilla/geckodriver/releases . After extracting it, move the binary file to ```/usr/local/bin``` and run ```chmod +x geckodriver``` on it.

install mysql + other stuff, option to move where database is saved, my.cnf file, etc
mysql stuff, create users for django