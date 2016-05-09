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

     sbt "runMain org.clulab.t2dm.OverweightClassifier [...]"

with `[...]` indicating the command line arguments to be specified. 

TODO: allow user to specify file to train on; allow user to give an example handle to predict