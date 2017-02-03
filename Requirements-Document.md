**Project Overview**

Google has released a set of tools for building distributed representations of words from a corpus of text. These tools represent individual words with a 300 feature matrix that encodes contextual information about each word. There is growing interest in the ability to relate words by their context and sentimental meaning over time as it can provide insight into various language used by the media, and Google’s tools provide a way to do that. This project will integrate Google’s language analysis tools into a web-based service for analysing word meanings over time. Immediate users will be researchers interested in language analysis, but it also has use in industries that would be interested in tracking sentimental changes in words over time.

**Glossary**

corpus - a set of words

CBOW/continuous bag of word - a model that predicts a target word from its context

skipgram -  a model that predicts context from a target word

similarity - a measure of likeness between words based on their vectors

tf-idf/term frequency inverse document - a measure of word importance

Valence

Arousal

**User stories:**

1) As a user, I want to be able to split a corpus of texts (given in a .csv file) into chunks based on publication date. The output should be either the CBOW or skipgram for each chunk.

-Test: Input a range of dates that will contain a small number of known articles, and verify that the expected articles and only the expected articles are in the chunk that is output.
Ensure that if a range of dates within which there are no articles to be found, an appropriate message is displayed to the user.

2) As a user, I want to be able to split a corpus of texts (given in a .csv file) into chunks based on other criteria such as source location. The output should be either the CBOW or skipgram for each chunk.

-Test: Input a location source that will contain a small number of known articles, and verify that the expected articles and only the expected articles are in the chunk that is output.
Ensure that if a location source from which there are no articles to be found, an appropriate message is displayed to the user.

3) As a user, I want to input a list of words in a text file, and receive back the N closest neighbors in each output matrix.

-Test: Input a list of simple words whose closest neighbors are known, and verify that the output is what is expected. Test with various N values.

4) As a user, I want to input a list of word pairs, and receive back the cosine distance in each output matrix.

-Test: Input a small list of pair words for which the cosine distance in each output matrix is known, and verify that the output is the expected results.

5) As a user, I want to input a list of words as a text file, and receive back the cosine distance in each output matrix for all possible pairs of words in the list. 

-Test: Input a small list of words for which the cosine distance for all possible pairs is calculated by hand, and verify that the output gives the expected results.

6) As a user, I want to specify a chunk of the corpus and receive measures of word frequency of a given keyword in that chunk. 

-Test: Input a chunk and keyword where the frequency of the word in that chunk is known, and verify that the output is the expected results.

7) As a user, I want to specify a chunk of the corpus and receive measures of relative word frequency of a given keyword in that chunk, as compared to a global word frequency in the entire corpus.

-Test: Test with a small global set in which the frequency of a specific word is known, and an input chunk where the frequency of the same word is known. Verify that both values that are output are the numbers that are expected.

8) As a user, I want to specify a chunk of the corpus and receive measures of average term frequency-inverse document frequency for each word in the chunk.

-Test: Input a chunk for which the average tf-idf for each word is known, and verify that the output is the expected result.

9) As a user, I want to specify a chunk of the corpus, as well as a pair of words x and y. For each article in the given chunk, I want to receive the probability that word y will appear in the article given that x appears in the article.

-Test:

10) As a user, I want to specify a chunk of the corpus, as well as a pair of words x and y. For each article in the given chunk, I want to receive the probability that word y will appear in the article given that x does not appear in the article.

-Test:

11) As a user, I want to specify a document and receive the average valence of all words contained in that document which also appear in the given sentiment dictionary.

-Test: Ensure that the system properly recognizes when a word appears in both the document and the given sentiment dictionary. Test with a document that contains few words which appear in the sentiment dictionary, whose average valence is known, and verify that the output contains all of the expected words and associated values.

12) As a user, I want to specify a document and receive the average arousal of all words contained in that document which also appear in the given sentiment dictionary.

-Test:Test with a document that contains few words which appear in the sentiment dictionary, whose average arousal is known, and verify that the output contains all of the expected words and associated values.

13) As a user, I want to specify a document and receive the average valence of the five words in the document with the highest tf-idf values.

-Test: Input a document with few words whose tf-idf  and valence values are known and verify that the output contains the correct words and their associated values. Test with documents with fewer than five words that appear in both the document and the sentiment dictionary to ensure that cases like this are properly handled (for example if there are only three, then the output should include only those three words and nothing extra)

14) As a user, I want to specify a document and receive the average average arousal of the five words in the document with the highest tf-idf values.

-Test: Input a document with few words whose tf-idf and arousal values are known and verify that the output contains the correct words and their associated values. Test with documents with fewer than five words that appear in both the document and the sentiment dictionary to ensure that cases like this are properly handled (for example if there are only three, then the output should include only those three words and nothing extra)

15) As a user, I want to specify articles by chunk and receive as output a visual representation (line graph) of metadata (average valence and arousal) changes over that selection of articles. I want to have the option to specify the aggregation granularity of the results.

-Test: Test with an input of articles whose metadata changes over a given period of time are known. Verify that the graph accurately represents this data.

16) As a user, I want to specify articles by a list of keywords and receive as output a visual representation (line graph) of metadata (average valence and arousal) changes over that selection of articles. I want to have the option to specify the aggregation granularity of the results.

-Test:Test with an input of articles whose metadata changes over a given period of time are known. Verify that the graph accurately represents this data. Verify that all articles which are expected to appear given a certain keyword actually do appear in the data by using a small set of articles and choosing a keyword for which the articles that it appears in and does not appear in are known.

17) As a user, I want to receive a .csv file of any visualized data that is output.

-Test: After receiving an outputted .csv file, it can be entered into a database and then input into the system as a chunk, and the graph and data should be the same as the first time the data was output.

**Stretch user stories:**

S1) As a user, I want to receive a visual representation of how pairwise distances in a given list of words changes across time.

-Test:

S2) As a user, I want to be able to automatically harvest documents and their metadata from a database.

-Test: Create a test document and try to automatically harvest it into a .csv file, and verify that all of the data and metadata are stored in the correct places.

S3) As a user, I want to be able to harvest time-stamped posts from social media websites, such as Facebook, given a list of user names.

-Test: Create a test post and try to automatically harvest it into a .csv file, and verify that all of the data and metadata are stored in the correct places.

S4) As a user, I want to input a specific keyword and receive as output a graph of the change in sentiment over time of all documents containing that keyword.

-Test: Input a keyword for which all documents it appears in are known, along with its sentiment over time, and verify that the graph outputs the expected values.

**Technical Resources**

Google’s word2vec tools:
 https://radimrehurek.com/gensim/

Newspaper articles on Albertan natural resources, to be used as input: http://www.ualberta.ca/hollis/files/articles-can.tgz
Tools to calculate tfidf: 
https://textblob.readthedoc.io/en/latet/index.html

Django web framework:
https://docs.djangoproject.com/en/1.10/

Mysql database:
https://dev.mysql.com/doc/

Apache web server:
https://httpd.apache.org/docs/

**Similar Products**
