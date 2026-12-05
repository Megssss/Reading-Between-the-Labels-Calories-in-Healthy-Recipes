# Reading Between the Labels: Calories in “Healthy” Recipes

**Meghana Chittineni | DSC 80 Final Project**

## Introduction

When searching for recipes online, many people rely on labels like "healthy" to decide what to cook. But on Food.com, tags are chosen by the people who post recipes, not assigned by any nutritional standard. So does the "healthy" tag actually tell you anything about what you're eating?

This project uses a dataset of recipes and reviews posted to [Food.com](https://www.food.com) since 2008. It has two parts: a **recipes** dataset with **83,782 recipes** and an **interactions** dataset with **731,927 user reviews and ratings**. After merging them and computing each recipe's average rating, the cleaned dataset has **83,782 rows**, one per recipe.

**Central question: Do recipes tagged "healthy" contain fewer calories per serving than recipes without the tag?**

Calories alone don't determine how healthy a recipe is, but they're one of the most common things people look at when trying to eat better. Checking whether the "healthy" tag lines up with lower calorie counts helps assess how informative user-generated labels are about calorie content, which matters for anyone who relies on recipe sites to make everyday food choices.

Later in the project, I also build a model that predicts a recipe's calories from information someone would see while browsing (its ingredients, number of steps, cooking time and tags) without looking at its nutrition label.

### Relevant Columns

| Column | Description |
|:---|:---|
| `name` | Recipe name |
| `id` | Unique recipe ID |
| `tags` | Food.com tags for the recipe, including `'healthy'` |
| `nutrition` | Calories per serving, followed by total fat, sugar, sodium, protein, saturated fat, and carbohydrates as percent of daily value (PDV) |
| `ingredients` | List of ingredients in the recipe |
| `n_ingredients` | Number of ingredients |
| `n_steps` | Number of steps in the recipe |
| `minutes` | Minutes to prepare the recipe |
| `rating` | Rating (1–5 stars) a user gave the recipe; from the interactions dataset |
| `avg_rating` | Average rating of each recipe, computed during data cleaning |

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning Summary

I left-merged the recipes and interactions datasets using `id` and `recipe_id` to retain all recipes, regardless of whether they had associated reviews. I replaced ratings of 0 with `NaN` because 0 is not a valid rating on the 1–5 rating scale.

I then calculated the average rating for each recipe and merged it back into the original recipes dataset to ensure that recipes with multiple reviews are not counted multiple times in the analysis.

I separated the `nutrition` column into seven numerical columns and converted `submitted` into datetime format. I also converted the recipe tags into lists and created the Boolean column `is_healthy`, which indicates whether a recipe contains the exact tag `'healthy'`.

The resulting dataset contains 83,782 rows and 21 columns, with no duplicate recipe IDs. Each row represents one unique recipe.

The distribution of calories is heavily right-skewed. While the median is 305.4 calories, the 99th percentile is 2,704.63 calories and the maximum is 45,609 calories.

Examining the recipes with the highest calorie counts reveals several potential large-batch recipes. However, without additional serving-size information, it is difficult to determine whether these values are legitimate or recording errors.

So, I retain these observations to avoid introducing bias through arbitrary removal. I use a logarithmic transformation for visualizations and the median for comparisons of typical calorie content, since it is less sensitive to extreme values.

#### Cleaned recipe-level dataset

|  | id | name | minutes | n_steps | n_ingredients | calories | is_healthy | avg_rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 333281 | 1 brownies in the world    best ever | 40 | 10 | 9 | 138.4 | False | 4.0 |
| 1 | 453467 | 1 in canada chocolate chip cookies | 45 | 12 | 11 | 595.1 | False | 5.0 |
| 2 | 306168 | 412 broccoli casserole | 40 | 6 | 9 | 194.8 | False | 5.0 |
| 3 | 286009 | millionaire pound cake | 120 | 7 | 7 | 878.3 | False | 5.0 |
| 4 | 475785 | 2000 meatloaf | 90 | 17 | 13 | 267.0 | False | 5.0 |

### Univariate Analysis
#### Distribution of Calories

<iframe src="assets/calories-distribution.html" width="800" height="600" frameborder="0" title="Distribution of Calories per Serving"></iframe>

As we can see, the distribution of calories per serving is unimodal on the logarithmic scale . It has a peak around 300–400 calories, with the median at 305.4 calories, and the middle 50% of recipes containing approximately 171–499 calories per serving.

The original calorie distribution is however, heavily right-skewed. Using a logarithmic transformation made the distribution easier to visualize while retaining the extreme positive calorie values. I excluded recipes with zero calories from this plot because the logarithm of zero is undefined.

#### Distribution of the Healthy Tag

<iframe src="assets/healthy-tag-distribution.html" width="800" height="600" frameborder="0" title="How Common Is the Healthy Tag?"></iframe>

Through this plot, we can see that only 16.4% of recipes are tagged as healthy, whereas 83.6% of them don't have that tag. So, recipes without the healthy tag are approximately 5 times more common than those that have healthy tags. 

Since the two groups differ considerably in size, comparing raw recipe counts in subsequent analyses can be misleading. Therefore, I use normalized distributions to compare calorie content across the two groups.

### Bivariate Analysis
#### Calorie Distribution by Healthy Tag

<iframe src="assets/healthy-calories-hist.html" width="800" height="600" frameborder="0" title="Do 'Healthy' Recipes Actually Have Fewer Calories?"></iframe>

The calorie distribution of recipes tagged as healthy is shifted to the left relative to that of recipes without the tag. Healthy-tagged recipes have a median of approximately 246 calories per serving, compared to 320 calories for recipes without the tag, which is a difference of about 23%.

However, there is substantial overlap between the two distributions, suggesting that the healthy tag alone is not a reliable indicator of low calorie content. While this visualization provides preliminary evidence in support of my research question, I will conduct a permutation test later to determine whether the observed difference in medians is statistically significant.

#### Relationship Between Number of Ingredients and Calories

<iframe src="assets/ingredients-calories.html" width="800" height="600" frameborder="0" title="Median Calories by Number of Ingredients"></iframe>

With the plot, we can see that there is a clear positive relationship between the number of ingredients in a recipe and its median calorie content. This evidences that recipes with more ingredients generally tend to contain more calories. 

I restricted this visualization to ingredient counts with at least 100 recipes because medians calculated from very small groups may not be representative of the overall trend. For instance, only one recipe contains 37 ingredients, with 10,687.7 calories. These observations are still retained in the original dataset.

This relationship suggests that `n_ingredients` could be a useful feature when building a model to predict calorie content.

### Interesting Aggregates
#### Nutritional Characteristics by Healthy Tag

| `is_healthy` | recipe_count | median_calories | median_fat | median_sugar | median_sodium | median_ingredients |
|---|---:|---:|---:|---:|---:|---:|
| False | 70,052 | 319.8 | 23 | 22 | 15 | 9 |
| True | 13,730 | 246.4 | 7 | 33 | 10 | 8 |

Fat, sugar and sodium are expressed as percentages of daily value (PDV).

Recipes tagged as healthy have lower median calorie, fat and sodium content than recipes without the tag. Interestingly, however, healthy-tagged recipes have a higher median sugar content, at 33% of the daily value compared to 22% for recipes without the tag.

This suggests that although the healthy tag corresponds to lower calorie content, it does not necessarily indicate lower values across all nutritional measurements. This reinforces the limitation of using calories alone to assess how healthy a recipe is.

## Assessment of Missingness

| Column | Missing count | Missing percentage |
|---|---:|---:|
| `name` | 1 | 0.0012% |
| `description` | 70 | 0.0836% |
| `avg_rating` | 2,609 | 3.11% |

### NMAR Analysis

The missingness of `avg_rating` could potentially be NMAR. Users who have a particularly disappointing experience with a recipe may choose not to submit a rating rather than leave a low rating. In this case, missingness would depend on the unobserved rating itself.

Additional data about users' satisfaction with recipes, including feedback from users who chose not to submit ratings, could help explain this missingness. If missingness could be explained entirely by such observed information, it could instead be considered MAR.

However, with the available data, I cannot conclusively determine whether `avg_rating` is NMAR.

### Missingness Dependency: Cooking Time

Recipes with missing ratings appear to take longer to prepare. One possible explanation is that users are less likely to try and subsequently rate time-consuming recipes.

So, we're investigating whether the missingness of 'avg_rating' depends on minutes.

- **Null hypothesis**: The distribution of cooking times is the same for recipes with and without missing average ratings.
- **Alternative hypothesis**: The distributions of cooking times differ between the two groups.
- **Test statistic**: Absolute difference in median cooking times. We use the median because cooking times may contain extreme values.

<iframe src="assets/missingness-minutes.html" width="800" height="600" frameborder="0" title="Missingness of Average Rating vs. Cooking Time"></iframe>

**Significance level:** 0.05.

The observed difference in median cooking times is 10 minutes. After 1,000 permutations, the largest simulated difference was only 5 minutes. None of the simulated test statistics reached or exceeded the observed statistic, resulting in an empirical p-value of 0.0. This does not imply that the true p-value is exactly zero.

Since the empirical p-value is below 0.05, I reject the null hypothesis. There is statistically significant evidence that the missingness of `avg_rating` depends on `minutes`.

This provides evidence against MCAR, although it does not conclusively establish MAR or rule out NMAR.

### Missingness Dependency: Total Fat

I also investigate whether the missingness of `avg_rating` depends on the total fat content of a recipe.

**Null hypothesis:** The distribution of total fat PDV is the same for recipes with and without missing average ratings.

**Alternative hypothesis:** The distribution of total fat PDV differs between the two groups.

**Test statistic:** Absolute difference in median total fat PDV. The median is used because nutritional measurements may contain extreme values.

**Significance level:** 0.05.

<iframe src="assets/missingness-fat.html" width="800" height="600" frameborder="0" title="Missingness of Average Rating vs. Total Fat"></iframe>

The observed difference in median total fat PDV is 1 percentage point. Of the 1,000 permutations performed, 393 produced a test statistic at least as large as the observed statistic, resulting in an empirical p-value of 0.393.

Since the p-value is greater than 0.05, I fail to reject the null hypothesis. There is insufficient evidence to conclude that the missingness of `avg_rating` depends on `total_fat_pdv`. However, this does not establish that the two variables are independent.


### Missingness Conclusion

The permutation tests provide evidence that the missingness of `avg_rating` depends on `minutes`, but insufficient evidence that it depends on `total_fat_pdv`.

Since missingness appears to depend on an observed variable, the results provide evidence against MCAR and are consistent with MAR. However, NMAR cannot be ruled out because missingness may also depend on unobserved factors, such as the rating a user would have given had they chosen to submit one.

## Hypothesis Testing

To investigate whether recipes tagged as healthy tend to contain fewer calories than recipes without the tag, I conduct a permutation test.

**Null hypothesis:** The distribution of calories is the same for recipes with and without the healthy tag. Any observed difference in median calories is due to random chance.

**Alternative hypothesis:** Recipes tagged as healthy tend to contain fewer calories per serving than recipes without the tag.

**Test statistic:** The difference in median calories between healthy-tagged and untagged recipes (healthy minus not tagged).

I chose the median instead of the mean because the calorie distribution is heavily right-skewed and contains extreme values. Since my research question specifically asks whether healthy-tagged recipes contain fewer calories, I use a one-sided permutation test.

**Significance level:** 0.05.

<iframe src="assets/perm-test-healthy.html" width="800" height="600" frameborder="0" title="Permutation Test: Difference in Median Calories (Healthy − Not)"></iframe>

### Conclusion

The observed difference in median calories between healthy-tagged and untagged recipes is −73.4 calories. After 1,000 permutations, the simulated differences ranged from approximately −8.5 to 9.7 calories. None of the simulated test statistics were less than or equal to the observed statistic, resulting in an empirical p-value of 0.0. This does not imply that the true p-value is exactly zero.

Since the empirical p-value is below my significance level of 0.05, I reject the null hypothesis. There is statistically significant evidence that recipes tagged as healthy tend to contain fewer calories per serving than recipes without the tag.

This supports the findings from my exploratory data analysis, where healthy-tagged recipes had approximately 23% lower median calorie content. However, this relationship does not imply causation, nor does it establish that recipes with the healthy tag are necessarily healthier overall.

## Framing a Prediction Problem

My prediction problem is to estimate the number of calories per serving in a recipe using information available without its nutrition label. Since calories are a continuous numerical variable, this is a **regression problem**.

My response variable is `calories`. I chose this variable because it directly relates to my initial investigation of whether the healthy tag corresponds to lower calorie content. A predictive model could help users estimate calorie content when nutritional information is unavailable.

I use **Root Mean Squared Error (RMSE)** as my primary evaluation metric because it measures prediction error in the same units as the response variable and penalizes large prediction errors more heavily than Mean Absolute Error (MAE). Large errors could be particularly misleading for users relying on calorie estimates. I also report MAE and R² as supplementary performance metrics.

At the time of prediction, I assume that information such as the number and types of ingredients, preparation time, number of steps and recipe tags is available. However, I exclude all nutritional measurements from the model because these would not be available in my intended prediction scenario.

I reserve 25% of the dataset as unseen test data to evaluate how well the model generalizes to new recipes.

## Baseline Model

For my baseline model, I use linear regression with three features:

- `n_ingredients`: A quantitative feature representing the number of ingredients in a recipe.
- `n_steps`: A quantitative feature representing the number of preparation steps.
- `is_healthy`: A binary nominal feature indicating whether the recipe contains the healthy tag.

The two quantitative features are passed directly into the model, while `is_healthy` is one-hot encoded. I use a `ColumnTransformer` and an sklearn `Pipeline` to combine preprocessing and model training.

I chose these features because they are available without nutritional information, and my exploratory analysis suggests that ingredient count and the healthy tag are associated with calorie content.

The baseline includes two quantitative features, one nominal feature and no ordinal features.

### Baseline Model Performance

The baseline model achieves a training RMSE of 627.6 calories and a test RMSE of 629.5 calories. The similarity between training and testing errors suggests that the model is not substantially overfitting.

Compared to a model that simply predicts the mean calorie content of the training data, which achieves a test RMSE of 637.4, my baseline model improves RMSE by approximately 1.24%.

However, the test R² of 0.024 indicates that the model explains only 2.4% of the variation in calorie content. Therefore, I do not consider this a good predictive model.

Although the number of ingredients, number of preparation steps and healthy tag provide some information about calorie content, they do not capture important characteristics such as the types of ingredients used. This motivates further feature engineering and the exploration of a model that can capture more complex relationships in the final model.

## Final Model

### Engineered Feature 1: Calorie-Dense Ingredient Count

The baseline model considers the number of ingredients but does not distinguish between ingredient types. To address this limitation, I create `dense_ingredient_count`, which counts ingredients containing keywords associated with potentially calorie-dense foods, such as butter, sugar, oil, flour and chocolate.

This feature captures information about recipe composition that the original ingredient count does not provide. However, it is an approximation because ingredient quantities are unavailable and keyword matching may not capture every relevant ingredient.

The median calorie content increases from 202.8 calories for recipes with no identified calorie-dense ingredients to 324.75 calories for recipes with two. This suggests that `dense_ingredient_count` captures potentially useful information about calorie content beyond the total number of ingredients.

### Engineered Feature 2: Meal-Type and Diet Tags

The baseline and `dense_ingredient_count` describe what is in a recipe, but not what kind of dish it is. A recipe's role in a meal shapes its calories per serving: a main dish is meant to be a full meal, while a beverage, appetizer or side dish is lighter. Recipe authors also add diet tags such as `low-calorie` and `low-fat` when they post a recipe. All of these tags are visible to someone browsing recipes, so they are available at the time of prediction.

I create one 0/1 indicator for each of nine tags: `desserts`, `main-dish`, `side-dishes`, `appetizers`, `beverages`, `salads`, `breakfast`, `low-calorie` and `low-fat`.

Several tags separate calorie levels clearly. Main dishes have a median of 422.1 calories per serving compared with 253.5 for all other recipes. Beverages (156.2), appetizers (219.9), low-fat (213.8) and low-calorie (226.3) recipes all fall well below the roughly 310–325 calories of recipes without those tags. Desserts are less extreme than I expected (287.2 vs. 308.9), possibly because desserts are often cut into many small servings. Because several tags show a clear difference in calories, they should give the model information that the ingredient counts do not.

I pass `minutes` into the model unchanged. Cooking time is heavily right-skewed (median 35 minutes, maximum over one million), and a log transformation would be a natural choice for a linear model. However, my final model is a decision tree, which chooses splits by the order of the values rather than their size. A log transformation preserves that order, so it generally does not add useful splitting information for a decision tree. I therefore leave `minutes` as is.

### Hyperparameter Selection

I tune two hyperparameters of the decision tree:

- `max_depth`: the number of questions the tree can ask before making a prediction. A shallow tree may miss real patterns, while a very deep tree can memorize noise in the training data.
- `min_samples_leaf`: the minimum number of recipes that must end up in each final group. Calories contain extreme outliers, so requiring larger groups means each prediction is an average over many recipes instead of being driven by a few extreme ones.

I search `max_depth` over 3, 5, 8, 10 and 15, and `min_samples_leaf` over 50, 100, 200, 400 and 800. I use three-fold cross-validation on the training data only, so the test set stays unseen.

### Model Selection and Hyperparameter Tuning

For my final model, I use a `DecisionTreeRegressor` because it can capture nonlinear relationships and interactions between features that linear regression cannot, such as a recipe being both a main dish and heavy in butter and cheese.

I keep the three baseline features (`n_ingredients`, `n_steps`, `is_healthy`), add `minutes` unchanged, and engineer two new features: `dense_ingredient_count` and nine meal-type and diet tag indicators. All transformations are inside the sklearn pipeline.

I use `GridSearchCV` with three-fold cross-validation to evaluate 25 combinations of `max_depth` and `min_samples_leaf`, selecting the combination with the lowest cross-validation RMSE.

The optimal hyperparameters are:

- `max_depth`: 8
- `min_samples_leaf`: 400

The selected model achieves a cross-validation RMSE of 618.62 calories. Neither best value is at the edge of the grid I searched. The large minimum leaf size shows that the model does best when each prediction averages many recipes, which makes sense given how extreme some calorie values are.

### Final Model Performance

| Model | Test RMSE | Test MAE | Test R² |
|:---|---:|---:|---:|
| Baseline (linear regression) | 629.5 | 278.4 | 0.024 |
| Final (decision tree) | 621.8 | 271.6 | 0.048 |

The final model improves on the baseline in all three metrics. Test RMSE, my primary metric, falls by 1.22%, from 629.5 to 621.8 calories. Test MAE improves by about 2.4% (278.4 to 271.6), and test R² roughly doubles from 0.024 to 0.048. The training RMSE (618.1) is close to the test RMSE (621.8), suggesting limited evidence of overfitting on this split.

However, the improvement is modest, and the model's predictive ability remains limited: it explains under 5% of the variation in calories. The most important limitation is that the dataset gives ingredient names but not quantities or serving sizes. Two recipes with the same ingredients can have very different calories per serving depending on how much of each ingredient is used, and the model cannot see that. Calories also contain extreme outliers, some of which may reflect whole batches entered as a single serving.

Therefore, although feature engineering and hyperparameter tuning improve accuracy over the baseline, recipe characteristics alone are not enough to estimate calories precisely. The model should not be relied on for precise calorie estimates.

## Fairness Analysis

To assess the fairness of my final model, I investigate whether it predicts calories equally accurately for recipes with and without the healthy tag.

This is relevant to my original research question because users searching for healthy recipes should be able to rely on calorie predictions to a similar extent as users browsing other recipes.

I use RMSE as my fairness evaluation metric, consistent with the primary metric used to evaluate my regression models.

**Null hypothesis:** The model is equally accurate for recipes with and without the healthy tag, and any observed difference in RMSE is due to random chance.

**Alternative hypothesis:** The model's prediction accuracy differs between recipes with and without the healthy tag.

**Test statistic:** Absolute difference in RMSE between the two groups. I use the absolute difference because I am interested in whether either group experiences worse predictive performance, rather than testing a specific direction.

**Significance level:** 0.05.

<iframe src="assets/fairness-permutation.html" width="800" height="600" frameborder="0" title="Fairness Analysis: Difference in RMSE"></iframe>

### Fairness Analysis Conclusion

The final model achieves an RMSE of 579.70 calories for recipes tagged as healthy and 629.72 calories for recipes without the tag, an absolute difference of 50.02 calories. The observed RMSE is lower for healthy-tagged recipes.

Of the 1,000 permutations performed, 667 produced a difference in RMSE at least as large as the observed difference, resulting in an empirical p-value of 0.667. Since this is greater than my significance level of 0.05, I fail to reject the null hypothesis. There is insufficient statistical evidence to conclude that the model's accuracy differs between healthy-tagged and untagged recipes. The observed gap is well within the range of differences that random shuffling of the labels produces, which reached over 300 calories.

That the shuffled differences are so large suggests that RMSE is very noisy for this data. Squaring errors lets a handful of recipes with extreme calorie counts dominate each group's RMSE, and the healthy group is much smaller than the untagged group, so its RMSE varies more from sample to sample. This variability may limit the power of the test: failing to reject the null does not show that the model is equally accurate for both groups, only that I cannot distinguish the difference I observed from chance.

Overall, I find no evidence that users searching for healthy recipes get less reliable calorie estimates than other users. However, the model's RMSE is high for both groups (roughly 580 to 630 calories), so its estimates should be treated as rough in either case.
