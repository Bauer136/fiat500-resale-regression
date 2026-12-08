# Predicting Used Fiat 500 Resale Price

**DS 3000 Introduction to Machine Learning - Group 12

Members: Daniel Giordano(251411924), Bauer Hannze(251439322), Hadden Christ(251370497), Benjamin Fenech(251437218)

## Problem: Our group has to predict the resale prices of Fiat 500's, by using the 8 features and different machine learning models.

## Dataset: The data was taken from dataset 11, from OpenML named Another-Dataset-on-used-Fiat-500. The dataset consist of 8 features(Price(target), model(Lounge,Pop,Sport), engine power, age in days, kilometers, previous owners, lat and lon). Link to Dataset: https://www.openml.org/search?type=data&sort=runs&id=46907 or check out data/README.md

## SETUP

Download the notebook and all the data in the data/Readme.md. Make sure to download all dependencies, this can be found in requirements.txt. 

## Exact Run Order

Initially Run Imports, Then Run Organizing Data, Exploratory Figures, Splitting Data, Baselines, Where the Baseline fails, and then TA Feedback - KNN Hyperparameter tuning. This should complete the run process for stage one.

For stage two, run Decision Trees, then Random Forest, XGBoost, MLP, Tuning MLP params, Optimizing Alpha and Learning Rate for found depth and width, Tuning alpha and Learning Rate even more, Conclusion: Comparing all the models. That would complete stage two.

For stage three, begin by running Final Comparison Table, Uncertainty, Failure Regime Analysis, Robustness/Sensitivity, Deployment Limitations, Smoke Test and finally Next Steps.

That should complete the entire run through

## Expected Runtime

It varies from computer to computer, however the average runtime was around 5 minutes. This is also assuming it's run all at once, and not run in separate intervals. 

Gen AI Disclosure — ChatGPT was used to assist with our report organization and editing. We were still responsible for verifying and ensuring the accuracy of the submitted work. 

REFERENCES 
[1] Paolocons, “Another Dataset on Used Fiat 500 (1538 Rows),” Kaggle, 2020. [Online]. Available: https://www.kaggle.com/datasets/paolocons/another-fiat-500-dataset-1538-rows 
[2] L. Breiman, “Random Forests,” Machine Learning, vol. 45, pp. 5–32, 2001, doi: 10.1023/A:1010933404324. 
[3] T. Chen and C. Guestrin, “XGBoost: A Scalable Tree Boosting System,” in Proc. 22nd ACM SIGKDD, 2016, pp. 785–794, doi: 10.1145/2939672.2939785. 
[4] F. Pedregosa et al., “Scikit-learn: Machine Learning in Python,” Journal of Machine Learning Research, vol. 12, pp. 2825–2830, 2011. 
