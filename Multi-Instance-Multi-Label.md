# Running experiments
## LocalBayes and Joint models

Experiment parameters are defined in properties files, which contain the settings for the experiment. My experiment properties files are in `/work/dfried/twitter_miml/`, you can copy these to your own directory and run them.

To run an experiment, you run the file `src/main/scala/edu/arizona/sista/twitter4food/IndividualsMIML.scala`. Use the flag `-props` to specify the properties file, and the flag `-outputFile` to specify a filename which the results will be written to. If `-outputFile` is missing, it will just print the results. You can run the file using sbt's `runMain` command. For example:


    sbt "runMain edu.arizona.sista.twitter4food.IndividualsMIML -props /work/dfried/twitter_miml/bvf0.1.properties"

will print the results. To write them to some other file such as `/tmp/bvf0.1_results.txt`, run

    sbt "runMain edu.arizona.sista.twitter4food.IndividualsMIML -props 
  /work/dfried/twitter_miml/bvf0.1.properties -outputFile /tmp/bvf0.1_results.txt"


Here are a description of the possible properties in the files. The names are case sensitive. The default values are given in lines 67 to 88 of IndividualsMIML.scala:

### State Classification Parameters
name | description
---|---
twoClassLR | set to `true` to use a binary classifier for the state prediction (this is the Joint - Two Class model)
thresholded | set to `true` to use the strict cutoff model (this is the Joint - Thresholded model)
onlyLocalTraining | set to `true` to disable EM training. This overrides twoClassLR and thresholded, producing the LocalBayes model
trainY | set to `false` to prevent the state classifier from being updated (combine with `thresholded = true` to have a static threshold of 0.5)
ySigma | regularization constant for the state prediction, default 1.0. Lower values produce stronger regularization

### User Classification Parameters
name | description
---|---
realValued | `true` or `false`. If `false`, use binary features from the tweets
zSigma | regularization constant for the user prediction, default 1.0. Lower values produce stronger regularization
binaryYFeatures | when using the normal y model (twoClassLR = false, and thresholded = false), set to `true` to force binarized features for the state prediction. You should be able to leave this to be the default, `false`.

### Experiment Parameters
name | description
---|---
evaluateOnDev | set to `true` to evaluate the model on the development set of users
excludeUsersWithMoreThan | set this to an integer value to filter out users from the training set with more than this many food tweets (the idea is that these users are more likely to be organizations)
resultsOut | set to a file path to print the individual predictions for the training (or dev, if `evaluateOnDev = true`) sets
initializeOrganizationsToNull | set to `true` to initialize users in the training set who have usernames that seem to be organizations (contain "restaurant", "blog", etc) to have null labels. This currently isn't implemented correctly

## LocalSVM
This model doesn't need a properties file and is run using a different class, `IndividualsBaseline`:

    sbt "runMain edu.arizona.sista.twitter.IndividualsBaseline -outputFile /path/to/output_file.txt"