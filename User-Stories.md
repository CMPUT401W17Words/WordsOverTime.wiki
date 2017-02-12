**User stories:**

1) As a user, I want to be able to split a corpus of texts (given in a .csv file) into chunks based on publication date. The output should be either the CBOW or skipgram for each chunk.

-Test: Input a range of dates that will contain a small number of known articles, and verify that the expected articles and only the expected articles are in the chunk that is output.
Ensure that if a range of dates within which there are no articles to be found, an appropriate message is displayed to the user.

** **Should this be written as: "As an admin, I want to specify a range of dates and receive a chunk of articles published during this range. The chunk should generate a matrix of words contained in it."? and similarly for #2?**

2) As a user, I want to be able to split a corpus of texts (given in a .csv file) into chunks based on source location. The output should be either the CBOW or skipgram for each chunk.

-Test: Input a location source that will contain a small number of known articles, and verify that the expected articles and only the expected articles are in the chunk that is output.
Ensure that if a location source from which there are no articles to be found, an appropriate message is displayed to the user.

3) As a user, I want to input a list of words in a text file, and receive back the N most similar words. Similarity is measured by how close in meaning two words are, and is found by finding the closest neighbors in the matrix of the list of words.

-Test: Input a list of simple words whose N most similar words are known, and verify that the output is what is expected. Test with various N values.

4) As a user, I want to input a list of word pairs, and receive back the cosine distance in each output matrix.

-Test: Input a small list of pair words for which the cosine distance in each output matrix is known, and verify that the output is the expected results.

** **Need to find out what exactly cosine distance is representing as well as what is meant by inputting as a text file**

5) As a user, I want to input a list of words as a text file, and receive back the cosine distance in each output matrix for all possible pairs of words in the list. 

-Test: Input a small list of words for which the cosine distance for all possible pairs is calculated by hand, and verify that the output gives the expected results.

6) As a user, I want to specify a chunk of the corpus and receive measures of word frequency of a given keyword in that chunk. 

-Test: Input a chunk and keyword where the frequency of the word in that chunk is known, and verify that the output is the expected results. If the specified keyword does not appear in the chunk, a message should be displayed to indicate this to the user.

7) As a user, I want to specify a chunk of the corpus and receive measures of relative word frequency of a given keyword in that chunk, as compared to a global word frequency in the entire corpus.

-Test: Test with a small global set in which the frequency of a specific word is known, and an input chunk where the frequency of the same word is known. Verify that both values that are output are the numbers that are expected. If the specified keyword does not appear in the chunk, a message should be displayed to indicate this to the user.

8) As a user, I want to specify a chunk of the corpus and receive measures of average term frequency-inverse document frequency for each word in the chunk.

-Test: Input a chunk for which the average tf-idf for each word is known, and verify that the output is the expected result.

9) As a user, I want to specify a chunk of the corpus, as well as a pair of words x and y. For each article in the given chunk, I want to receive the probability that word y will appear in the article given that x appears in the article.

-Test: input x and y and the specific chunk of corpus in which the probability or x y both in the article is known, and verify that the output is the expected result. 

** **Need to ask the client to elaborate what it is that they want for this story and the next one**

10) As a user, I want to specify a chunk of the corpus, as well as a pair of words x and y. For each article in the given chunk, I want to receive the probability that word y will appear in the article given that x does not appear in the article.

-Test: input x and y and the specific chunk of corpus in which the probabilities of interest is  known, and verify that the output is the expected result. 

11) As a user, I want to specify a document and receive the average valence of all words contained in that document which also appear in the given sentiment dictionary.

-Test: Ensure that the system properly recognizes when a word appears in both the document and the given sentiment dictionary. Test with a document that contains few words which appear in the sentiment dictionary, whose average valence is known, and verify that the output contains all of the expected words and associated values. 
If there are no words in the document that also appear in the sentiment dictionary, then a message should be displayed to the user.

12) As a user, I want to specify a document and receive the average arousal of all words contained in that document which also appear in the given sentiment dictionary.

-Test: Input a document that contains few words which appear in the sentiment dictionary, whose average arousal is known, and verify that the output contains all of the expected words and associated values.
If there are no words in the document that also appear in the sentiment dictionary, then a message should be displayed to the user.

13) As a user, I want to specify a document and receive the average valence of the five words in the document with the highest tf-idf values.

-Test: Input a document with few words whose tf-idf  and valence values are known and verify that the output contains the correct words and their associated values. Test with documents with fewer than five words that appear in both the document and the sentiment dictionary to ensure that cases like this are properly handled (for example if there are only three, then the output should include only those three words and nothing extra)
If there are no words in the document that also appear in the sentiment dictionary, then a message should be displayed to the user.

14) As a user, I want to specify a document and receive the average arousal of the five words in the document with the highest tf-idf values.

-Test: Input a document with few words whose tf-idf and arousal values are known and verify that the output contains the correct words and their associated values. Test with documents with fewer than five words that appear in both the document and the sentiment dictionary to ensure that cases like this are properly handled (for example if there are only three, then the output should include only those three words and nothing extra)
If there are no words in the document that also appear in the sentiment dictionary, then a message should be displayed to the user.

15) As a user, I want to specify a chunk of articles based on publication date or source and receive as output a visual representation (line graph) of metadata (average valence and arousal) changes over that selection of articles. I want to have the option to specify the aggregation granularity of the results.# ways to split

-Test: Input a chunk of articles whose metadata changes over a given period of time are known. Verify that the graph accurately represents this data.

16) As a user, I want to specify articles by a list of keywords and receive as output a visual representation (line graph) of metadata (average valence and arousal) changes over that selection of articles. I want to have the option to specify the aggregation granularity of the results.

-Test: Input a list of keywords that appear in articles whose metadata changes over a given period of time are known. Verify that the graph accurately represents this data. Verify that all articles which are expected to appear given a certain keyword actually do appear in the data by using a small set of articles and choosing a keyword for which the articles that it appears in and does not appear in are known.

17) As a user, I want to receive a .csv file of any visualized data that is output.

-Test: After receiving an outputted .csv file, it can be entered into a database and then input into the system as a chunk, and the graph and data should be the same as the first time the data was output.

18) As an admin, I want to store a corpus of text into an indexed database that is optimized for word search.

-Test: Input a small corpus of text into the created indexed database and ensure that all articles from the corpus are appropriately stored.

19) As an unauthorized user, I want to be able to authenticate through a login in order to access the application.

-Test: Verify that an unauthorized user cannot access the application. Then verify that all aspects of the application are available after authenticating.

**Stretch user stories:**

S1) As a user, I want to receive a visual representation of how pairwise distances in a given list of words changes across time.

-Test: Input a list of words for which the change in pairwise distance over time is known, and verify that the visual output accurately captures this data.

S2) As a user, I want to be able to automatically harvest documents and their metadata from a database.

-Test: Create a test document and try to automatically harvest it into a .csv file, and verify that all of the data and metadata are stored in the correct places.

S3) As a user, I want to be able to harvest time-stamped posts from social media websites, such as Facebook, given a list of user names.

-Test: Create a test post and try to automatically harvest it into a .csv file, and verify that all of the data and metadata are stored in the correct places.

S4) As a user, I want to input a specific keyword and receive as output a graph of the change in sentiment over time of all documents containing that keyword.

-Test: Input a keyword for which all documents it appears in are known, along with its sentiment over time, and verify that the graph outputs the expected values.


#) what if words not in dictionary
#)