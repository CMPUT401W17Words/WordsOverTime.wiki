User Manual
==============
In the WordsOverTime website, you are able to search documents and pull out values from them to see the change in word usage over time. The website has an easy-to-use user interface to input words over a time period. The website will then take your inputs and make those into queries that search a database containing several thousand documents and a dictionary of words containing values attributed to them (such as valence and arousal). Once the queries have been completed, the results will be gotten and e-mailed to the user, where they can view not only the results but also a graph displaying how the results change over that time period.

To use the website, you scroll down to the analysis section. You input some valid words for at least one of seven subcategories. Once your process has begin, all you need to do is just wait. Due to the long waiting process, it is a necessity to enter an e-mail so your results can be sent to you.

The main features of our website include:
* Selecting a starting date and an ending date for the range of documents to search over
* Selecting when to split the dates (either by year, month or week)
* Being able to get the N-closest related neighbours of any given words
* Being able to get the Cosine distance of a pair of any given words
* Being able to get the average TF/IDF of any given words
* Being able to get the pairwise conditional probabilities (i.e. when word 1 and word 2 are in the same document, when word 1 is in a document but word 2 isn't, etc.) for any given pair of words
* Being able to get the average valence and average arousal of given words
* Being able to get the top 5 average valence and top 5 average arousal of given words
* Being able to get the average valence and average arousal without any word input over the selected time period
* Being able to get the top 5 average valence and top 5 average arousal without any word input over the selected time period
* Being able to get the word frequency and relative word frequency of given words
* Being able to input a properly formatted text file for N-Neighbours, Cosine Distance, Pairwise Probabilities, Word Frequency and Relative Word Frequency
* Being able to get the results via e-mail and viewing them on the provided links
* Being able to view a graph of the results
* Being able to receive matrices of the results where appropriate

Here is a step-by-step walkthrough of the site's basic usage:

1. Select the start and end dates for the section of the corpus you wish to examine
2. Select a granularity, which segments the corpus into chunks
3. For each analysis to be performed, enter the appropriate parameters in the format specified by the field. For text fields, either filling out the field or uploading a .txt file is appropriate, but not both.
4. Enter your email.
5. Submit. The results will be emailed to you when the analyses are complete. Depending on the types of analyses, this may take several days.
6. The email you receive will contain links to a graph for each analysis as well as a CSV file corresponding to each graph. Each analysis can be uniquely identified by its numeric string. The email will also report any errors that have occurred. Errors typically occur when a word is sparse in the corpus.

For any questions, further information, or to report an issue, please email WordsOverTimeProject@gmail.com or submit an issue on our Github.

A PDF version of this document can be found here. <https://drive.google.com/open?id=0B29QNvUy1tjoRXRlQ0ZnUVB3MkE>

Admin Notes
=============
Note that we assume you are working off a Linux machine. If you aren't then these steps may be different for you.

In order to work upon the WordsOverTime website, you will first need to clone the Git repo.  
```git clone https://github.com/CMPUT401W17Words/WordsOverTime.git```

Next, as this code was built upon Python version 2.7, make sure you have that version installed. If you don't, run:
```sudo apt-get update```
```sudo apt-get install python2.7```

As well, make sure the following programs are installed:  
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
```CREATE DATABASE Generated_Data;```  
```quit;```

Here you may want to edit mysql's config file, usually found at one of: 
/etc/my.cnf
/etc/mysql/my.cnf
$MYSQL_HOME/my.cnf

The version we used is below, but WILL need to be modified to your particular setup
Before making changes to this file, run 
```service mysql stop```

    #############################################
    #
    # The MySQL database server configuration file.
    #
    # You can copy this to one of:
    # - "/etc/mysql/my.cnf" to set global options,
    # - "~/.my.cnf" to set user-specific options.
    # 
    # One can use all long options that the program supports.
    # Run program with --help to get a list of available options and with
    # --print-defaults to see which it would actually understand and use. 
    # 
    # For explanations see
    # http://dev.mysql.com/doc/mysql/en/server-system-variables.html
    
    #
    # * IMPORTANT: Additional settings that can override those from this file!
    #   The files must end with '.cnf', otherwise they'll be ignored.
    #
    
    !includedir /etc/mysql/conf.d/
    !includedir /etc/mysql/mysql.conf.d/
    
    [mysqld]
    #buffer_pool_size is how much ram you're willing to give mysql. on dedicated machines this should be ~75% of total system ram
    innodb_buffer_pool_size = 6000M
    #log_file_size is just that. how much stuff it remembers. should be 20% of buffer pool
    innodb_log_file_size = 1500M
    #How big of a packet can be sent. Some queries in this system may send very large packets. This may need to be raised in the future.
    max_allowed_packet = 64M
    
    #the following five options will greatly increase speed of database entry, but should be disabled during normal use```
    innodb_doublewrite = 0
    skip-log-bin
    skip-sync_binlog
    innodb_support_xa = 0
    innodb_flush_log_at_trx_commit = 2
    
    #These four determine how long mysql will wait for another command. We raised them to compensate for long queries
    wait_timeout = 28800
    interactive_timeout = 28800
    connect-timeout= 31536000
    net_write_timeout = 28800 
    
    #############################################

In addition, if you wish to store the database in a different drive you may wish to edit /etc/mysql/mysql.conf.d/mysqld.cnf
http://stackoverflow.com/questions/1795176/how-to-change-mysql-data-directory has a good guide on the proccess.

after editing mysql config files, run:
```sudo /etc/init.d/mysql restart```

Now we make the database with:
```python manage.py makemigrations```
```python manage.py makemigrations words```
```python manage.py migrate```
And finally, pass the absolute path of your sentiment dict and your articles can to this next command.
```python manage.py generatedatabase```



But we're not done yet! now we need to start the server. 

for basic service using Django's server application, you need to do a few things
in the file /WordsOverTime/mysite/settings.py you need to add your ip address into the ALLOWED_HOSTS list, found on line 28.

It  should look something like ```ALLOWED_HOSTS = ['199.116.235.53']``` when you finish with it.

Then, run
```sudo ufw allow 8000```
```python manage.py runserver 0.0.0.0:8000```

You can now connect to the words application at 'your.ip.addr.ess:8000/words'

But for more stable, secure performace, follow the following instructions instead 
Run these commands:
```sudo pip install gunicorn```
```sudo apt-get install nginx```
Next, we need to change the configs for these two. 
Nginx has a list of sites available at /etc/nginx/sites-available
Navigate there and create a file named 'WordsOverTime'

and paste this in that file, but replace 127.0.0.1 with a name referring to your server:

    server {
        listen 80;
        server_name 127.0.0.1;
        proxy_read_timeout 3000s;

        location = /favicon.ico { access_log off; log_not_found off; }
        location /static/ {
                root /WordsOverTime/words;
        }

        location / {
                include proxy_params;
                proxy_pass http://unix:/tmp/WordsOverTime.sock;
        }
    }

Next, make a symbolic link to it in the sites-enabled folder with:
```sudo ln -s /etc/nginx/sites-available/WordsOverTime /etc/nginx/sites-enabled/WordsOverTime```

Next, navigate to /etc/systemd/system and make a file named 'gunicorn.service' with the contents

    [Unit]
    
    Description=gunicorn daemon
    After=network.target
    
    [Service]
    User=ubuntu
    Group=www-data
    WorkingDirectory=/WordsOverTime
    ExecStart=/usr/bin/gunicorn --workers 3 --bind unix:/tmp/WordsOverTime.sock mysite.wsgi:application --timeout 3000
    
    [Install]
    WantedBy=multi-user.target

Then call:
```sudo systemctl enable gunicorn```
```sudo systemctl start gunicorn```
```sudo ufw allow 'Nginx Full'```

And then restart your system
after it loads up, you should be able to connect to ipaddress/words

And go to http://127.0.0.1/, where the website will be displayed for you.

In order to run the Selenium tests, you must download GeckoDriver from https://github.com/mozilla/geckodriver/releases . After extracting it, move the binary file to ```/usr/local/bin``` and run ```chmod +x geckodriver``` on it.
