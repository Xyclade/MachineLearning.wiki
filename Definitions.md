|Definition | Synonyms | Explanation | 
|---|---|---|
| Baseline model | - | A model in which the inputs are completely ignored as predictors.. Only the mean of former outputs is used to predict the output for a new value | 
| Classification | - | A measure of the relation between one set of values (for example height and weight) and a labeling output value (for example gender) |
| Conditional Probability | - | the likelihood of observing one thing given some other thing that we already know about |
| Decision boundary | Separating hyperplane | splits data in separate groups (for classification) | 
|Ground Truth | | A base for which you know its truth, to test your machine learning algorithm against, for example a representative set of emails that are classified ham or spam | 
| jittering | - | Adding noise to a plot to 'separate out'  the points to reduce the amount of over-plotting |
| Kernel trick | - | |
| Linear Regression | - | Common problem: predicted values that are far from the inputs seen in the past are usually very bad, as there are not enough datapoints for these predictions. (basically LR is good at interpolation but bad at extrapolation). Linear regression can be verified by plotting a noise graph. If this noise graph contains a signal, LR is not strong enough for this dataset to be a good predictor.  | 
| Median | - | point in the center of the dataset in a distribution | 
| Mean Squared Error (MSE) | - | The mean of all squared errors on a dataset, a common measure to verify the performance of a machine learning algorithm | 
| Mean | ' Weighted average' | The weighted average value, or the MU in a normal distribution |
| Monotonicity / linearity | - |  A strong assumption made by linear regression that changing the input (for example up) will always make the output linearly change (for example go down, but never back up). | 
| Naive ... | - | Making the assumption of Statistical independence without being certain that it is correct | 
| Naive Bayes classifier | Simple Bayes, Independence Bayes | A classifying method that does not take into account the relation between individual traits.For example, a fruit may be considered to be an apple if it is red, round, and about 3" in diameter. A naive Bayes classifier considers each of these features to contribute independently to the probability that this fruit is an apple, regardless of the presence or absence of the other features.  |
| Overfitting | - |  | 
| Pearson correlation | - | |
| Predictors | Features | The input of a machine learning algorithm | 
|R Squared Measure | - |  A measure for comparing your ML Algorithm against a ground truth (for example taking the mean of all values as output). It is limited between 0 and 1, thus multiplying it by 100 gives you a percentage of the performance versus a 'simple mean calculation'. This is done by taking the RMSE for the ML algorithm (x) and the RMSE for the 'simple mean calculation' (y)  and then computing: 1 - (x / y)
| Prior | - | Base rate information: how often is label a known to happen in relation to label b in the basis | 
| Regression | - | A measure of the relation between one set of values (for example height and gender) and a numeric output value (for example weight)  |
| Rooted Mean Squared Error (RMSE) | - |  Simply the root of the mean squared error, to get absolute error values without blowing them up by squaring. A very common and popular measure to compare performance when adding or removing features (inputs) to a Machine learning algorithm, and comparing ML algorithms. NOTE: this measure tells nothing about how reasonable a ML Algorithm performs, just how it performs in comparison to another ML Algorithm|
| Separability/ Additivity | - | A strong assumption in Linear Regression that individual pieces of information have no correlation, and thus can be added individually. For example, a smoker lives 1 year shorter than a no smoker, and a soccer player lives 3 years longer than someone who doesn't, This would result in  avg. age - 1 + 3 for a smoking soccer player, ignoring any possible correlation between playing soccer and smoking causing a longer or shorter live due to body stressing | 
| Spearman's correlation | - | | 
| Squared Error | - | When you try to predict value y (true output) and you guess h (hypothesis about y) then the squared error is  ( y - h)^2  | 
| Statistical independence | Independent, stochastically independent | There is no relation between the occurrence of A and the occurrence of B | 
| Supervised Learning | - | Machine learning where there is structured(labeled) input and structured(labeled) output (learning by instruction)|
|Term Document Matrix (TDM) | - | An N x M matrix in which the terms found among all documents define the rows and the documents themselves define the columns | 
| Unsupervised learning | - | Method of machine learning that attempts to turn unstructured data into structured (labeled) data (think of clustering) |
| Vector Space Modelling (VSM) | - | The collective term under which calculating a TDM is covered | 
