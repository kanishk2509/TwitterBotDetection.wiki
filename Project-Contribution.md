Kanishka's contribution

***

1. ApproachV1 - Bag of words approach, Sample implementation of Classifiers on some data. Not based on any of the papers. Its just their to test the classifiers hands on before implementing the real training set.

2. ApproachV2 - Bag of words approach, loosely based on ApproachV1. Input a user id and the program will mine real time twitter data, send it to classifier and the classifier will tell if its a bot oot.

3. ApproachV3 - Implementation of Paper 1 (Step 3 and 4) as mentioned in the proposal doc. Mined real time twitter data with the following account properties (feature vectors) for each account from the raw dataset to generate a training dataset:
   * age
   * in out ratio (followers to following ratio)
   * favorites ratio 
   * status ratio 
   * account reputation
   * avg tweet per day 
   * hashtags ratio 
   * user mentions ratio
   * malicious URL ratio

4. ApproachVx - Sentiment and Semantics, partial implementation of paper 2 of the proposal doc as well another paper mentioned in the readme file. This approach uses the above defined metrics as well as few sentimental and semantic based additional metrics as below:

   * Average Tweet Sentiment for all tweets belonging to a user
   * Average Tweet Similarity (Cosine similarity) between all tweets belonging to a user
   * Average frequency of URLs in all tweets belonging to a user
   * Standard deviation of user's following
   * Standard deviation of user's followers
   * Sentiment of user's description
   * Similarity in URLs posted by users as bot tend to promote similar URLs to generate traffic  (Cosine similarity)
   * Total number of tweets


***
