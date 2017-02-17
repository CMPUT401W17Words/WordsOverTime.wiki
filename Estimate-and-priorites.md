# **Must do (minimum viable product):**

1) As an admin, I want to be able to split a corpus of texts (given in a .csv file) into chunks based on publication date. The output should be either the CBOW or skipgram matrix for each chunk.
* Time Estimate: 
* Assigned person:

2) As an admin, I want to be able to split a corpus of texts (given in a .csv file) into chunks based on source location. The output should be either the CBOW or skipgram matrix for each chunk.
* Time Estimate: 
* Assigned person:

3) As a user, I want to input a list of words, and receive back the N most similar words. Similarity is measured by how close in meaning two words are, and is found by finding the closest neighbors in the matrix of the list of words.
* Time Estimate: 
* Assigned person:

6) As a user, I want to specify a chunk of the corpus and receive measures of word frequency of a given keyword in that chunk.
* Time Estimate: 2 days
* Assigned person: Connor

8) As a user, I want to specify a chunk of the corpus and receive measures of average term frequency-inverse document frequency for each word in the chunk.
* Time Estimate: 5 days
* Assigned person: Connor

11) As a user, I want to specify a document and receive the average valence of all words contained in that document which also appear in the given sentiment dictionary.
* Time Estimate: 
* Assigned person:

12) As a user, I want to specify a document and receive the average arousal of all words contained in that document which also appear in the given sentiment dictionary.
* Time Estimate: 
* Assigned person:

15) As a user, I want to specify a chunk of articles based on publication date or source and receive as output a visual representation (line graph) of metadata (average valence and arousal) changes over that selection of articles. I want to have the option to specify the aggregation granularity of the results.
* Time Estimate: 1 week
* Assigned person: Connor (the graph display part)

16) As a user, I want to specify articles by a list of keywords and receive as output a visual representation (line graph) of metadata (average valence and arousal) changes over that selection of articles. I want to have the option to specify the aggregation granularity of the results.
* Time Estimate: 1 week
* Assigned person: Connor (the graph display part)

18) As an admin, I want to store a corpus of text into an indexed database that is optimized for word search.
* Time Estimate: 
* Assigned person: 

17) As a user, I want to receive a .csv file of any visualized data that is output.
* Time Estimate: 
* Assigned person:

# **Should do:**

4) As a user, I want to input a list of word pairs, and receive back the cosine distance in each output matrix.
* Time Estimate: 
* Assigned person:

7) As a user, I want to specify a chunk of the corpus and receive measures of relative word frequency of a given keyword in that chunk, as compared to a global word frequency in the entire corpus.
* Time Estimate: 2 days
* Assigned person:

13) As a user, I want to specify a document and receive the average valence of the five words in the document with the highest tf-idf values.
* Time Estimate: 5 days (should be reduced once work to calculate valence and tf-idf are finished)
* Assigned person: Connor

14) As a user, I want to specify a document and receive the average arousal of the five words in the document with the highest tf-idf values.
* Time Estimate: 5 days (should be reduced once work to calculate arousal and tf-idf are finished)
* Assigned person:

19) As an unauthorized user, I want to be able to authenticate through a login in order to access the application.
* Time Estimate: 
* Assigned person:

# **Would be nice:**

5) As a user, I want to input a list of words, and receive back the cosine distance in each output matrix for all possible pairs of words in the list.
* Time Estimate: 
* Assigned person:

9) As a user, I want to specify a chunk of the corpus, as well as a pair of words x and y. For each article in the given chunk, I want to receive the probability that word y will appear in the article given that x appears in the article.
* Time Estimate: 
* Assigned person:

10) As a user, I want to specify a chunk of the corpus, as well as a pair of words x and y. For each article in the given chunk, I want to receive the probability that word y will appear in the article given that x does not appear in the article.
* Time Estimate: 
* Assigned person:

S1) As a user, I want to receive a visual representation of how pairwise distances in a given list of words changes across time.
* Time Estimate: 
* Assigned person:

S2) As a user, I want to be able to automatically harvest documents and their metadata from a database.
* Time Estimate: 
* Assigned person:

S3) As a user, I want to be able to harvest time-stamped posts from social media websites, such as Facebook, given a list of user names.
* Time Estimate: 
* Assigned person:

S4) As a user, I want to input a specific keyword and receive as output a graph of the change in sentiment over time of all documents containing that keyword.
* Time Estimate: 
* Assigned person: