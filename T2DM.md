# Overweight Classifier
The Twitter accounts we've extracted have been split into 60% train, 20% dev, and 20% test. Currently the Overweight Classifier will train on the training set and test on dev. Which features the classifier uses are determined by command line arguments:

     -u unigrams, from the account's description and tweets
     -b bigrams, from the account's description and tweets
     -c cosine similarity, between the TFIDF vector of the account and the TFIDF of the overweight corpus
     -d dictionaries, currently using foodWords.txt and hashtags.txt
     
TODO: to be implemented in the future

     -t topics, perhaps using LDA
     -e embeddings, currently being adjusted

To run the overweight classifier, use the following `sbt` command

     sbt "runMain org.clulab.twitter4food.t2dm.OverweightClassifier [...]"

with `[...]` indicating the command line arguments to be specified. 

TODO: allow user to specify file to train on; allow user to give an example handle to predict

# Configurations

For anyone wishing to create their own classifier using these resources, see `org.clulab.twitter4food`. This directory contains the most up-to-date contributions to this project. Within this directory, there are a few notable files to be aware of when customizing your code:

* `t2dm.OverweightClassifier`, as outlined above.
* `featureclassifer.ClassifierImpl`, which each of the classifiers extend. This parent class contains many methods that are useful regardless of the specific task any given classifier is designed for.
* `struct` contains many useful representations of Twitter data. Additionally, `struct.FeatureExtractor` provides a streamlined means for adding new features to a classifier. There are flags for using the pre-defined features as well as a function for adding custom features on top of those included.
* `util` contains various utilities, most notably `FileUtils` (standardizes loading and saving to files containing TwitterAccount information) and `TestUtils` (includes functions for performing analysis on the results of a classifier).
* `twitter4j.TwitterAPI` is a wrapper for the most relevant information extracted through `twitter4j` (see http://twitter4j.org/en/index.html for more information).