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

replacing `[...]` with the command line arguments to be specified. You will be prompted with two questions concerning how the classifier should be run. First is if you would like the overwrite the existing model file. Typing 'yes' will train a new model from the training data and save it when it's finished, and typing 'no' will load the classifier from an existing model file that is assumed to have come from a run that was trained and saved previously. Second is what partition of the data you would like to test on. Typing 'dev' will train on `train` and test on `dev`, and typing 'test' will train on `train+dev` and test on `test` (as mentioned above). 

Note that `src/main/resources/application.conf` is used for keeping track of file locations (and can be used for logging strings of any purpose). These file paths are given simple variable names to make the code less verbose. The current contents of `application.conf` exemplify its use: variables can be instantiated simply with the `=` operator; variables can be used within the file via the `${}` operator which removes the need for quotations for the remainder of the name; and variables can be nested within one another via `{}` code blocks. To use these in your application, load a config object, then call `config.getString()` with the appropriate name. For example,

     val config = ConfigFactory.load
     val accountsFile = config.getString("classifiers.features.followerAccounts") // '.' accesses the nested variables

Many of the large data files are hosted on our research servers. Depending on what you're trying to run, you may have to replace the corresponding variables with the file path on your local file system.

# Overview of the Repository

For anyone wishing to create their own application using these resources, see `src/main/scala/org/clulab/twitter4food`. This directory contains the most up-to-date contributions to this project. Within this directory, there are a few notable files to be aware of when customizing your code:

* `t2dm.OverweightClassifier`, as outlined above.
* `featureclassifer.ClassifierImpl`, which each of the classifiers extend. This parent class contains many methods that are useful regardless of the specific task any given classifier is designed for.
* `struct` contains many useful representations of Twitter data. Additionally, `struct.FeatureExtractor` provides a streamlined means for adding new features to a classifier. There are flags for using the pre-defined features as well as a function for adding custom features on top of those included.
* `util` contains various utilities, most notably `FileUtils` (standardizes loading and saving to files containing TwitterAccount information) and `TestUtils` (includes functions for performing analysis on the results of a classifier).
* `twitter4j.TwitterAPI` is a wrapper for the most relevant information extracted through `twitter4j` (see http://twitter4j.org/en/index.html for more information).

`src/main/resources/org/clulab/twitter4food` is where data, model weights, and results are stored. Many files in `application.conf` refer to this directory. The `twitter4j` subdirectory just contains the keys we generated for accessing the Twitter API. `featureclassifier` is where the bulk of the files are, organized by their purpose. That being said, most of what the code refers to in these directories will not be present on this repository simply because the files are two large. 

If you have any questions, please feel free to contact `tishihara@email.arizona.edu` or `adityak@email.arizona.edu`.