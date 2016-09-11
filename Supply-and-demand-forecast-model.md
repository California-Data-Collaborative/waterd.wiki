# Supply forecast model

This is not a model per se, but a simple constant daily maximum available supply assumption. It's the sum of the maximum daily recycled water output and the maximum that can be drawn from storage.

# Demand forecast model

The demand forecast is trained on the time series of historical usage. 

The target variable is the amount delivered and the basic features used are day-of-week and week-of-year. This is easily extensible to other windowed or lagged variables. We also tested weather based predictors. The default model is ordinary least squares over a linear model. We've also implemented a gradient boosted decision tree using the same predictors.

Features can be added using `engineerFeatures` in common.R. A new algorithm can be implemented as well. It has to be added to the config object in common.R, training is implemented in train.R, and in-app scoring is implemented in server.R.