Welcome to the TwitterBotDetection wiki! 

The project is implemented as one of the ECTS requirements for University of Passau, Germany.

The project evaluates certain approaches as mentioned in the project report. Each "ApproachV(n)" directory is a stand alone implementation of respective approaches.

The word "training dataset" and "test dataset" thereby refers to real-time mined data from Twitter. The base dataset used was only annotated for "user-id" and "bots/humans".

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
11. User description

