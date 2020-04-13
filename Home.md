# **Introduction**

This ICP is to run sentimental analysis on movie reviews using nltk and naive baiyes classifier to get the accuracy and also understand the split of training and testing data.

## Objectives

1. Use the source code and change the train/test ratio and compare your findings with original train/test split (80/20). Explain why you are observing these changes (if any).

2. Also change the validation reviews and run the model again. Report any changes you observe and explain your results. 

## Tools Used
### Python, nltk, naive bayes classifier, jupyter.

## Results

1. When we change the split ratio, we get the following accuracies:

![](https://github.com/saxena-anshit/ICP10/blob/master/ICP10/1.JPG)

The split ratio depends on the specific dataset and how we have processed the data. For (70/30), (80/20) and (90/10) splits we can see that the accuracy is low, which may be because there is not enough dataset for testing. But for (50/50) and (60/40) splits we see that the accuracy is a bit higher as the testing set is larger. This may also happen due to small dataset and also we are training the model only once, we are not using epochs.

2. When we change the reviews, we get the following results:

![](https://github.com/saxena-anshit/ICP10/blob/master/ICP10/2.JPG)
![](https://github.com/saxena-anshit/ICP10/blob/master/ICP10/3.JPG)
![](https://github.com/saxena-anshit/ICP10/blob/master/ICP10/4.JPG)
![](https://github.com/saxena-anshit/ICP10/blob/master/ICP10/5.JPG)

As you can see the model predicted 2 cases wrong (2 and 4), because according to the model certain words belong to the positive class even though the review is negative. Also in case 1, we changed the word 'amazing' to 'outstanding' and the probability increased a lot as for the model 'outstanding' carries more weightage as a positive word.
