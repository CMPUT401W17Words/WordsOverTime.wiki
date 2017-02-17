### High Level Architecture:

![HLA](http://i.imgur.com/ddYGpZQ.png)

======================

### Component Diagram:

![](https://github.com/CMPUT401W17Words/WordsOverTime/blob/master/component2.png)

Client components:


Word Analysis Requester: handles user input, such as when a user requests a word analysis to be performed

Word Analysis Display: displays the results of a word analysis graphically

Corpus CSV File Source: a database of CSV files held by the stakeholders containing corpora to be processed and entered into the Word Database

Server components:


Word Analysis Coordinator: receives a user's request for a word analysis, then handles it by asking Word Data Retrieval for the necessary data and the Word Data Analyzer to perform the necessary analyses. The results are then sent to the requesting client.

Word Data Analyzer: implements the algorithms specified by the stakeholders for analyzing word data

Word Data Retrieval: queries the Word Database to get word data

CSV File Processor: parses and processes corpora data in CSV files into a format suitable for a SQL database

Word Data Entry: receives data from the CSV File Processor to enter into the Word Database

Word Database: mySQL database that stores words and associated metadata based on corpora fed from CSV files

======================

### Sequence Diagrams:

User requesting an analysis:
![](https://github.com/CMPUT401W17Words/WordsOverTime/blob/master/sequence.png)

Admin entering corpula into the database:
![](https://github.com/CMPUT401W17Words/WordsOverTime/blob/master/sequence4.png)

======================

### UML Class Diagram for Processing Layer:
![](https://github.com/CMPUT401W17Words/WordsOverTime/blob/master/uml2.png)