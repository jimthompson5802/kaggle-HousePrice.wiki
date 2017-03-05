# Stacked Model Architecture

The diagram below shows the high-level model stacking architecture, which is composed of three stages. The top-level stage, called Level 0, is composed of three modeling algorithms: Gradient Boosting (gbmL0), Extreme Gradient Boosting (xgbL0) and Random Forest (rngrL0). The second stage, Level 1, is composed of a Neural Network (nnetL1) model and Gradient Boosting (gmbL1). The predictions from Level 1 are blended at Level 2 by geometric weighting.

Feature Sets in the diagram reprsents one or more sets of attributes created for the Level 0 models.

![](https://github.com/jimthompson5802/kaggle-HousePrice/blob/master/src/stack_model/figure/unnamed-chunk-1-1.png)