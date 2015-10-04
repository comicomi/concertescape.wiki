#Evaluation of Item-to-item recommender

After building two Item-to-item recommenders which use different similarity measures (LogLikelihood Similarity and Tanimoto Coefficient), it was required to determine which these two perform better in terms of providing the user with better recommendations. 

To evaluate a Item-to-item recommender there are couple of Evaluators available in [Apache Mahout™](http://mahout.apache.org/). For the needs of the evaluation of the Item-to-item recommenders built for this application AverageAbsoluteDifferenceRecommenderEvaluator was chosen. This evaluator computes the average absolute difference between predicted and actual ratings for users. This means that the smaller the value of evaluation score is the better are the recommendations provided by the recommender.

Below are presented results of the evaluation of both Item-to-item recommenders with AverageAbsoluteDifferenceRecommender evaluator:
* 1.436776 evaluation score for LogLikelihood Similarity based Item-to-item recommender;

![](https://github.com/comicomi/concertescape/blob/master/v2.0/images/evaluation/LogLikelihood.PNG?raw=true)

* 1.433868 evaluation score for Tanimoto Coefficient based Item-to-item recommender.

![](https://github.com/comicomi/concertescape/blob/master/v2.0/images/evaluation/Tanimoto.PNG?raw=true)

This means that Tanimoto Coefficient based Item-to-item recommender is slightly better than LogLikelihood Similarity based Item-to-item recommender in making the recommendations to the user.