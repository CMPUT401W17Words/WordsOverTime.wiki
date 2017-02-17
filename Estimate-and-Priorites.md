## Must Do (Minimum Viable Product) (Sprint 3)

1) As an admin, I want to be able to split a corpus of texts (given in a .csv file) into chunks based on publication date. The output should be either the CBOW or skipgram matrix for each chunk.
* Time Estimate: 1 day
* Assigned To: D'Arcy/Tiegan (MySQL), 

2) As an admin, I want to be able to split a corpus of texts (given in a .csv file) into chunks based on source location. The output should be either the CBOW or skipgram matrix for each chunk.
* Time Estimate: 1 day
* Assigned To: D'Arcy/Tiegan (MySQL), 

3) As a user, I want to input a list of words, and receive back the N most similar words. Similarity is measured by how close in meaning two words are, and is found by finding the closest neighbors in the matrix of the list of words.
* Time Estimate: 3 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

6) As a user, I want to specify a chunk of the corpus and receive measures of word frequency of a given keyword in that chunk.
* Time Estimate: 2 days
* Assigned To: D'Arcy/Tiegan (MySQL), Connor (Django)

8) As a user, I want to specify a chunk of the corpus and receive measures of average term frequency-inverse document frequency for each word in the chunk.
* Time Estimate: 5 days
* Assigned To: D'Arcy/Tiegan (MySQL), Connor (Django)

11) As a user, I want to specify a document and receive the average valence of all words contained in that document which also appear in the given sentiment dictionary.
* Time Estimate: 2 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

12) As a user, I want to specify a document and receive the average arousal of all words contained in that document which also appear in the given sentiment dictionary.
* Time Estimate: 2 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

15) As a user, I want to specify a chunk of articles based on publication date or source and receive as output a visual representation (line graph) of metadata (average valence and arousal) changes over that selection of articles. I want to have the option to specify the aggregation granularity of the results.
* Time Estimate: 7 days
* Assigned To: D'Arcy/Tiegan (MySQL), Connor (Django) (the graph display part)

16) As a user, I want to specify articles by a list of keywords and receive as output a visual representation (line graph) of metadata (average valence and arousal) changes over that selection of articles. I want to have the option to specify the aggregation granularity of the results.
* Time Estimate: 7 days
* Assigned To: D'Arcy/Tiegan (MySQL), Connor (Django) (the graph display part)

17) As a user, I want to receive a .csv file of any visualized data that is output.
* Time Estimate: 3 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

18) As an admin, I want to store a corpus of text into an indexed database that is optimized for word search.
* Time Estimate: 2 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

## Should Do (Sprint 4)

4) As a user, I want to input a list of word pairs, and receive back the cosine distance in each output matrix.
* Time Estimate: 4 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

7) As a user, I want to specify a chunk of the corpus and receive measures of relative word frequency of a given keyword in that chunk, as compared to a global word frequency in the entire corpus.
* Time Estimate: 2 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

13) As a user, I want to specify a document and receive the average valence of the five words in the document with the highest tf-idf values.
* Time Estimate: 5 days (should be reduced once work to calculate valence and tf-idf are finished)
* Assigned To: D'Arcy/Tiegan (MySQL), Connor (Django)

14) As a user, I want to specify a document and receive the average arousal of the five words in the document with the highest tf-idf values.
* Time Estimate: 5 days (should be reduced once work to calculate arousal and tf-idf are finished)
* Assigned To: D'Arcy/Tiegan (MySQL), 

19) As an unauthorized user, I want to be able to authenticate through a login in order to access the application.
* Time Estimate: 5 days
* Assigned To: 

## Would Be Nice (Sprint 5)

5) As a user, I want to input a list of words, and receive back the cosine distance in each output matrix for all possible pairs of words in the list.
* Time Estimate: 4 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

9) As a user, I want to specify a chunk of the corpus, as well as a pair of words x and y. For each article in the given chunk, I want to receive the probability that word y will appear in the article given that x appears in the article.
* Time Estimate: 6 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

10) As a user, I want to specify a chunk of the corpus, as well as a pair of words x and y. For each article in the given chunk, I want to receive the probability that word y will appear in the article given that x does not appear in the article.
* Time Estimate: 6 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

S1) As a user, I want to receive a visual representation of how pairwise distances in a given list of words changes across time.
* Time Estimate: 9 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

S2) As a user, I want to be able to automatically harvest documents and their metadata from a database.
* Time Estimate: 12 days
* Assigned To: D'Arcy/Tiegan (MySQL), 

S3) As a user, I want to be able to harvest time-stamped posts from social media websites, such as Facebook, given a list of user names.
* Time Estimate: 12 days
* Assigned To: 

S4) As a user, I want to input a specific keyword and receive as output a graph of the change in sentiment over time of all documents containing that keyword.
* Time Estimate: 10 days
* Assigned To: D'Arcy/Tiegan (MySQL), 