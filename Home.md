Welcome to the VIP-K-Nearest-Neighbors-Naive-Bayes-Logistic-Regression wiki!

## Over Fitting:
small change  in train data results in large change in the model.  if alpha is 0, we have over fitting or high variance problem. 
 
## Under Fitting:
High Bias. Alpha is very large - problem of under flitting. 
How to find right Alpha: Using K in k-fold validation or Alpha in Naive Bayes theorem.. 

## How to get feature importance in Naive Bayes?
p(Wi/Y=1) sort by desc order, top features will have higher imp features for positive class. 
p(Wi/Y=0) sort by desc order, top features will have higher imp features for negative class.

## Intemperatibility:
Sq -> Yq
Sq = [w1,w,2,w3,w,4....sn]

I am concluding, Yq=1 because Xq containing  words w3,w6,w10 which have a high value of P(w3|y=1) ,  P(w6|y=1), P(w10|y=1)
similarly we can say for negative  where y=0

 


  




