Welcome to the TwitterBotDetection wiki! 

The project is implemented as one of the ECTS requirements for University of Passau, Germany.

The project evaluates certain approaches as mentioned in the project report. Each "ApproachV(n)" directory is a stand alone implementation of respective approaches.

The word "training dataset" thereby refers to real-time mined data from Twitter. The base Kaggle dataset[2] used was only annotated for "user-id" and "bots/humans".

Classifiers used in the project :
1. Decision Tree
2. Random Forest
3. Naive Bayes

ApproachV1
----------
Bag of words approach, simple implementation to evaluate different classifiers' accuracy on the training dataset.

ApproachV2 
----------
Derived from ApproachV1. Implementation :
- Input a user-id
- The program mines twitter data in real time using Twitter APIs
- Send it to selected classifier
- Train the classifier, if not already done 
- Classifier predicts if the input user-id is a bot or human.

ApproachV3
----------
Extraction of following features to generate the training dataset.
1. Corrected Conditional Entropy
2. Average Spam Probability 'avg[P(spam|M)]' : Average probability of all the user's tweets belonging to 'spam'
3. Account properties such as 
   * User Age
   * In-Out ratio
   * Average tweet per day
   * Favorites ratio
   * Status ratio
   * Account reputation
   * Hashtags ratio
   * User mentions ratio
   * URL ratio

Implementation :
- Train classifiers (DT, RF, MNB) with the above training dataset.
- To test, input a twitter user id along with a classifier of choice.
- Program will mine real time twitter data for this test id.
- Post mining, the program sends the data to chosen classifiers. 
- The classifier generates an output (0 or 1) predicting whether the test id is a bot(1) or human(0).
- Navigate to 'ApproachV3/src' folder. 
- Type the following command on the terminal:

  python3 BotClassifier.py 'test user id' 'rf|dt|nb'

Example : 

  python3 BotClassifier.py 16712547 rf

ApproachV4
----------
Extraction of following features to generate the training dataset.
1. Average Tweet Sentiment
2. Average Tweet Similarity
3. Average frequency of URLs
4. Standard deviation of user's following
5. Standard deviation of user's followers
6. Average Frequency of @username mentioned in all the tweets
7. Average number of "unique" urls in all the tweets, since bots tend to share similar urls over time.
8. Length of user description
9. Sentiment of user description
10. Total number of tweets

Implementation is same as ApproachV3.

