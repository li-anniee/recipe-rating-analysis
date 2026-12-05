# Protein Per Bite: Do High-Protein-Density Recipes Get Lower Ratings?

**By: Annie Li**

## Introduction

I recently started going to the gym and paying more attention to the nutritional content of the food I eat. When looking for recipes that provide more protein relative to their calories, I wondered whether these recipes are rated differently from other recipes. Healthy food is often assumed to taste worse, but is this actually reflected in how people rate recipes online?

Our project explores the question: **Do recipes with a higher protein-to-calorie ratio receive lower average ratings than other recipes?**

The answer could be useful for people trying to meet their nutritional goals while still finding recipes they enjoy, as well as recipe creators who want to make nutritious meals that appeal to others.

Our data comes from Food.com and was originally collected for a recommender systems research paper at UC San Diego. The recipes dataset contains 83,782 rows, each representing a recipe, while the interactions dataset contains 731,927 rows of user reviews and ratings.

Throughout our analysis, we define high-protein-density recipes as those whose protein-to-calorie ratio is at or above the 75th percentile. This does not necessarily mean that these recipes are low in total calories, since we are measuring protein relative to calories rather than either quantity individually.

The columns most relevant to our analysis are:

| Column | Description |
|---|---|
| `id` | Unique recipe ID used to match recipes with their reviews |
| `nutrition` | List containing calories and the percent daily values of six nutrients |
| `rating` | Star rating provided by a user |
| `average_rating` | Mean numerical rating for each recipe, calculated during cleaning |
| `calories` | Number of calories in a recipe |
| `protein_pdv` | Protein as a percent of the recommended daily value |
| `protein_per_calorie` | Protein percent daily value divided by calories |
| `recipe_category` | Whether a recipe belongs to the high-protein-density group or the other recipes group |
| `minutes` | Number of minutes required to prepare a recipe |
| `n_steps` | Number of preparation steps |
| `n_ingredients` | Number of ingredients |
| `tags` | Food.com tags describing a recipe |
| `description` | Description provided by the recipe contributor |
| `submitted` | Date the recipe was posted |

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

Before exploring the relationship between protein density and recipe ratings, we performed the following cleaning steps.

1. **Merged recipes with interactions.** We performed a left merge using recipe IDs so that every recipe in the recipes dataset was retained, including recipes without reviews. This was important because dropping recipes without reviews would prevent us from examining the missingness of their ratings later.

2. **Replaced ratings of 0 with missing values.** Food.com ratings range from 1 to 5 stars. A rating of 0 represents an interaction where the user did not provide a numerical rating. Including these zeros when calculating average ratings would artificially lower the averages, so we replaced them with `NaN`.

3. **Calculated the average rating for each recipe.** Since a recipe can receive multiple ratings, we grouped the interactions by recipe ID and calculated the mean of the available numerical ratings. We then merged these averages back into the recipes dataset as `average_rating`. We also calculated the number of valid ratings for each recipe. There were 2,609 recipes without an average rating, either because they had no reviews or because none of their reviewers provided a numerical rating.

4. **Separated the nutrition column into seven numerical columns.** Nutrition information was originally stored as a string containing a list of seven values. We extracted these values into `calories`, `total_fat_pdv`, `sugar_pdv`, `sodium_pdv`, `protein_pdv`, `sat_fat_pdv`, and `carbs_pdv`. This allowed us to analyze individual nutrients rather than treating the entire list as one value.

5. **Converted tags and submission dates.** We converted `tags` into lists and `submitted` into datetime values. This allowed us to identify specific recipe tags and extract submission years for our prediction model.

6. **Created protein density and recipe categories.** We divided `protein_pdv` by `calories` to create `protein_per_calorie`. There were 26 recipes with zero recorded calories, so we assigned their protein-to-calorie ratios and recipe categories missing values rather than dividing by zero. The 75th percentile of protein per calorie was approximately 0.113. Recipes at or above this threshold were categorized as high protein density, resulting in 20,939 high-protein-density recipes and 62,817 other recipes.

We also noticed some unusually large values in the dataset, including extremely long preparation times and high calorie counts. These may reflect errors in user-submitted recipe information. We retained these observations in the dataset but limited the displayed range of some visualizations so that the main distributions could be seen more clearly.

Below are the first five rows of our cleaned DataFrame, showing selected columns relevant to our research question.

| name | minutes | n_steps | calories | protein_pdv | protein_per_calorie | recipe_category | average_rating |
|---|---:|---:|---:|---:|---:|---|---:|
| 1 brownies in the world best ever | 40 | 10 | 138.4 | 3 | 0.022 | Other Recipes | 4 |
| 1 in canada chocolate chip cookies | 45 | 12 | 595.1 | 13 | 0.022 | Other Recipes | 5 |
| 412 broccoli casserole | 40 | 6 | 194.8 | 22 | 0.113 | High Protein Density | 5 |
| millionaire pound cake | 120 | 7 | 878.3 | 20 | 0.023 | Other Recipes | 5 |
| 2000 meatloaf | 90 | 17 | 267.0 | 29 | 0.109 | Other Recipes | 5 |

### Univariate Analysis

<iframe src="assets/avg-rating-hist.html" width="100%" height="500" frameborder="0"></iframe>

The distribution of average recipe ratings is heavily concentrated near 5 stars. Approximately 73% of rated recipes have an average rating of at least 4.5, while fewer than 2% have an average rating below 3. Many recipes only have one numerical rating, which helps explain why there are noticeable spikes at whole-number ratings.

<iframe src="assets/protein-per-calorie-hist.html" width="100%" height="500" frameborder="0"></iframe>

The distribution of protein per calorie is right-skewed, with a noticeable spike at zero for recipes with no recorded protein. The dashed line represents the 75th percentile, which we use as the cutoff for our high-protein-density category.

### Bivariate Analysis

<iframe src="assets/rating-by-category-box.html" width="100%" height="500" frameborder="0"></iframe>

Both recipe categories have a median average rating of 5. However, the lower quartile is slightly lower for high-protein-density recipes, at approximately 4.33 compared to 4.5 for other recipes. Although the distributions appear similar overall, this suggests there may be a small difference in ratings between the two groups.

<iframe src="assets/rating-by-decile.html" width="100%" height="500" frameborder="0"></iframe>

When recipes are divided into ten groups based on protein per calorie, we see a slight decrease in mean average rating as protein density increases. The mean rating decreases from approximately 4.68 in the lowest decile to around 4.60 in the highest deciles. The difference is small, but the general trend is consistent with our research question.

### Interesting Aggregates

The following table compares the nutritional content, preparation time, number of ratings, and average ratings of the two recipe categories. The 26 recipes with undefined protein-to-calorie ratios are excluded from this comparison.

| Recipe Category | Number of Recipes | Median Calories | Median Protein PDV | Median Minutes | Median Number of Ratings | Mean Average Rating |
|---|---:|---:|---:|---:|---:|---:|
| High Protein Density | 20,939 | 362.9 | 59 | 40 | 1 | 4.602 |
| Other Recipes | 62,817 | 281.2 | 11 | 35 | 1 | 4.633 |

High-protein-density recipes have more than five times the median protein PDV of other recipes (59 vs. 11). Interestingly, their median calorie count is also higher (362.9 vs. 281.2). This is because our categories are defined by protein relative to calories rather than total calories alone. Their mean average rating is approximately 0.03 stars lower than that of other recipes.

We also wanted to explore whether preparation time could help explain this difference, since recipes that require more time may be rated differently from quicker recipes.

| Recipe Category | 0–15 min | 16–30 min | 31–60 min | 1–2 hrs | 2+ hrs |
|---|---:|---:|---:|---:|---:|
| High Protein Density | 4.624 | 4.629 | 4.599 | 4.606 | 4.543 |
| Other Recipes | 4.678 | 4.621 | 4.609 | 4.635 | 4.625 |

This pivot table shows the mean average rating by recipe category and preparation time. High-protein-density recipes have slightly lower ratings in four of the five preparation time categories, with 16–30 minutes being the exception. This suggests that preparation time alone may not explain the small difference in ratings between the two groups.

## Assessment of Missingness

### NMAR Analysis

We believe that the missingness of `average_rating` could be NMAR (not missing at random). A recipe's average rating is missing when it has no reviews or when none of its reviewers provide a numerical rating. One possibility is that users who were disappointed with a recipe may be less inclined to leave a rating. If the probability of a rating being missing depends on the rating that a user would have given, the missingness would be NMAR.

Additional information, such as how many users viewed, saved, or actually tried each recipe, could help us better understand why certain recipes have missing ratings. Information about why users chose not to provide a numerical rating would also be useful. If these observed variables sufficiently explain the missingness, it could instead be considered MAR (missing at random).

### Missingness Dependency

Of the 83,782 recipes in our dataset, 2,609 have missing average ratings. We conducted two permutation tests to investigate whether the missingness of `average_rating` depends on other columns in our dataset.

For both tests, we used the absolute difference in means between recipes with missing average ratings and recipes with non-missing average ratings as our test statistic. We performed 1,000 permutations and used a significance level of 0.05.

#### Missingness of Average Rating and Number of Steps

- **Null hypothesis:** The missingness of `average_rating` does not depend on `n_steps`.
- **Alternative hypothesis:** The missingness of `average_rating` depends on `n_steps`.
- **Test statistic:** Absolute difference in mean number of steps between recipes with and without missing average ratings.
- **Significance level:** 0.05.

<iframe src="assets/missingness-nsteps-dist.html" width="100%" height="500" frameborder="0"></iframe>

Recipes with missing average ratings have approximately 11.55 steps on average, compared to 10.06 steps for recipes with non-missing average ratings. This gives an observed absolute difference of approximately 1.49 steps.

<iframe src="assets/missingness-nsteps-perm.html" width="100%" height="500" frameborder="0"></iframe>

None of the 1,000 simulated test statistics were at least as large as our observed statistic, resulting in an empirical p-value of 0. Since this is below our significance level of 0.05, we reject the null hypothesis.

Our results suggest that the missingness of `average_rating` depends on `n_steps`. One possible explanation is that recipes with more steps require more effort, which may discourage users from making and subsequently rating them.

#### Missingness of Average Rating and Protein PDV

- **Null hypothesis:** The missingness of `average_rating` does not depend on `protein_pdv`.
- **Alternative hypothesis:** The missingness of `average_rating` depends on `protein_pdv`.
- **Test statistic:** Absolute difference in mean protein PDV between recipes with and without missing average ratings.
- **Significance level:** 0.05.

Recipes with missing average ratings have a mean protein PDV of approximately 34.4, compared to 33.1 for recipes with non-missing average ratings. The observed absolute difference is approximately 1.29.

<iframe src="assets/missingness-protein-perm.html" width="100%" height="500" frameborder="0"></iframe>

Our permutation test resulted in a p-value of 0.197. Since this is greater than our significance level of 0.05, we fail to reject the null hypothesis.

We do not have sufficient evidence to conclude that the missingness of `average_rating` depends on `protein_pdv`. This is relevant to our research question because protein content is one of the main variables in our analysis. However, failing to reject the null hypothesis does not establish that the two variables are independent or that missing ratings cannot introduce bias.

## Hypothesis Testing

Our exploratory data analysis showed that high-protein-density recipes tend to have slightly lower average ratings than other recipes. We conducted a permutation test to determine whether this observed difference could reasonably be explained by random chance.

- **Null hypothesis:** High-protein-density recipes and other recipes have the same mean average rating, and any observed difference is due to random chance.
- **Alternative hypothesis:** High-protein-density recipes have a lower mean average rating than other recipes.
- **Test statistic:** Mean average rating of high-protein-density recipes minus mean average rating of other recipes.
- **Significance level:** 0.05.

We chose a permutation test because we are comparing two groups of recipes from an observed dataset. Under the null hypothesis, the recipe category should not be associated with the rating, so we can shuffle the category labels to simulate the distribution of our test statistic under the null.

We chose a signed difference in means because our alternative hypothesis is directional. Smaller, more negative test statistics provide stronger evidence that high-protein-density recipes receive lower ratings. An absolute difference would not distinguish between higher and lower ratings.

The mean average rating of high-protein-density recipes was approximately 4.602, compared to 4.633 for other recipes. Our observed test statistic was approximately -0.0315 stars.

<iframe src="assets/hypothesis-test-perm.html" width="100%" height="500" frameborder="0"></iframe>

None of the 1,000 simulated test statistics were as low as our observed statistic, giving us an empirical p-value of 0.

Since our empirical p-value is below our significance level of 0.05, we reject the null hypothesis. Our results suggest that high-protein-density recipes tend to receive slightly lower average ratings than other recipes.

However, the difference is only about 0.03 stars. While this difference is statistically significant, it may not be particularly meaningful to someone choosing between recipes. We also cannot conclude from this test that higher protein density causes lower ratings.

## Framing a Prediction Problem

For our prediction problem, we aim to predict a recipe's average rating using information available when the recipe is first posted.

**Prediction type:** Regression.

Since average recipe ratings are numerical values ranging from 1 to 5, we chose to build a regression model rather than a classification model.

**Response variable:** `average_rating`.

We chose average rating because it is the main outcome of our research question. After investigating whether protein density is associated with recipe ratings, we wanted to see how well ratings could be predicted using nutritional information and other recipe characteristics.

**Evaluation metric:** Root mean squared error (RMSE).

We chose RMSE because it is measured in the same units as our response variable, making it easy to interpret the magnitude of our prediction errors in stars. RMSE also penalizes larger prediction errors more heavily, which is useful because most recipes have high ratings and we want to avoid making particularly inaccurate predictions for recipes with lower ratings. We also report R² to evaluate how much of the variation in ratings our model explains.

**Time of prediction:** When a recipe is first posted.

At this point, we have access to the recipe's nutrition information, preparation time, number of steps, number of ingredients, tags, description, and submission date. We do not yet know how many ratings the recipe will receive or what users will say about it. Therefore, we exclude ratings, reviews, and the number of ratings from our model features.

We used an 80/20 train-test split, training our models on 64,938 rated recipes and evaluating them on the remaining 16,235 recipes. Both the baseline and final models use the same train-test split to allow for a fair comparison.

## Baseline Model

Our baseline model is a linear regression implemented using a single sklearn Pipeline.

The model uses three features:

| Feature | Feature Type | Original Column |
|---|---|---|
| `calories` | Quantitative | `nutrition` |
| `protein_pdv` | Quantitative | `nutrition` |
| `n_steps` | Quantitative | `n_steps` |

We chose calories and protein PDV because they are directly related to our research question. We also included the number of steps because the complexity of a recipe may influence how much users enjoy making it.

All three features are quantitative, so no categorical encoding was necessary.

Our baseline model achieved the following performance on the unseen test set:

| Model | Test RMSE | Test R² |
|---|---:|---:|
| Baseline Linear Regression | 0.6359 | -0.0002 |

The baseline model is not particularly good. Its RMSE indicates that its prediction errors have a magnitude of approximately 0.64 stars, while its R² is slightly negative. This suggests that the model performs about as well as, or slightly worse than, simply predicting the mean rating.

Given that most recipes have average ratings close to 5, predicting ratings using only calories, protein PDV, and the number of steps appears to be difficult. We wanted to see whether including more information about the recipes and using a more flexible model would improve performance.

## Final Model

### Feature Engineering

For our final model, we included additional features and engineered new ones to better capture characteristics of recipes that may influence their ratings.

**Additional nutritional and preparation information**

We included all seven nutritional values, along with preparation time and the number of ingredients. Nutrients such as sugar, fat, and sodium may influence how a recipe tastes, while preparation time and the number of ingredients may affect how convenient or difficult it is to make.

**Protein per calorie**

We created a feature by dividing protein PDV by calories. This allows the model to directly consider the relationship explored in our hypothesis test. For recipes with zero recorded calories, we assigned this feature a value of zero to avoid division by zero and allow those recipes to be included in the model.

**Recipe tag indicators**

We created binary indicators for the following Food.com tags: `easy`, `beginner-cook`, `quick-and-easy`, `healthy`, `low-calorie`, `vegetarian`, `desserts`, `main-dish`, `comfort-food`, and `for-large-groups`. We also included the total number of tags associated with each recipe.

These features provide information about the type of recipe and its intended audience. For example, users may evaluate a quick weekday meal differently from a dessert or a meal intended for a large gathering. These distinctions would be difficult to capture using nutrition information alone.

**Description length**

We calculated the length of each recipe's description. A more detailed description may reflect the amount of effort a contributor puts into sharing a recipe or provide additional context that helps users decide whether to make it.

**Submission year**

We extracted the year from each recipe's submission date and one-hot encoded it. Recipes posted in different years may receive different ratings because of changes in Food.com's user base, food preferences, or rating behavior over time.

All feature transformations were implemented within a single sklearn Pipeline.

### Model Selection and Hyperparameter Tuning

We chose a random forest regressor with 100 trees for our final model. Unlike linear regression, a random forest can capture nonlinear relationships and interactions between features. For example, sugar content may have a different relationship with ratings for desserts than it does for main dishes.

We selected two hyperparameters to tune:

| Hyperparameter | Values Tested |
|---|---|
| `max_depth` | 5, 10, 15 |
| `min_samples_leaf` | 20, 50 |

We chose `max_depth` because it controls how complex individual trees can become. We chose `min_samples_leaf` because requiring more observations in each leaf can help prevent the model from fitting noise in the training data. This is especially relevant to our dataset because many recipes have only one numerical rating, making their average ratings potentially sensitive to individual preferences.

We used GridSearchCV with three-fold cross-validation on the training data, selecting the combination that minimized cross-validated RMSE.

The best-performing hyperparameters were:

- `max_depth = 10`
- `min_samples_leaf = 20`

The model was then refitted on the full training set and evaluated on the same test set used for our baseline model.

### Model Performance

| Model | Test RMSE | Test R² |
|---|---:|---:|
| Baseline Linear Regression | 0.6359 | -0.0002 |
| Final Random Forest | 0.6324 | 0.0109 |

The final model performs slightly better than the baseline on unseen data, with a lower RMSE and a higher R². The RMSE decreased from 0.6359 to 0.6324, an improvement of approximately 0.55%.

However, the improvement is small, and the final model still explains very little of the variation in average ratings. One possible reason is that many recipes have only one rating, and individual preferences are difficult to capture using recipe characteristics alone.

The additional information provided by our engineered features and the random forest's ability to capture nonlinear relationships may have contributed to the improvement. While the final model outperforms the baseline, predicting how much someone will enjoy a recipe remains difficult using only information available at the time of posting.

## Fairness Analysis

For our fairness analysis, we wanted to determine whether our final model performs worse for recipes that require more preparation time than for quicker recipes.

We defined our two groups as follows:

- **Group X:** Long recipes that take more than 30 minutes to prepare (8,966 test recipes).
- **Group Y:** Quick recipes that take 30 minutes or less to prepare (7,269 test recipes).

We chose RMSE as our evaluation metric because it is the same metric we used to evaluate our regression models. A higher RMSE indicates larger prediction errors.

- **Null hypothesis:** Our model is fair with respect to preparation time. Its RMSE for long recipes and quick recipes is approximately the same, and any observed difference is due to random chance.
- **Alternative hypothesis:** Our model is unfair with respect to preparation time. Its RMSE for long recipes is higher than its RMSE for quick recipes.
- **Test statistic:** RMSE of long recipes minus RMSE of quick recipes.
- **Significance level:** 0.05.

We performed a permutation test using the predictions from our fitted final model on the test set. We kept the actual ratings and predicted ratings fixed and shuffled the preparation time group labels 1,000 times. Larger positive test statistics provide stronger evidence for our alternative hypothesis.

The observed performance for each group was:

| Recipe Group | Test RMSE |
|---|---:|
| Long Recipes | 0.656 |
| Quick Recipes | 0.601 |

Our observed difference in RMSE was approximately 0.055 stars.

<iframe src="assets/fairness-perm.html" width="100%" height="500" frameborder="0"></iframe>

Only one of the 1,000 simulated test statistics was at least as large as our observed statistic, resulting in a p-value of 0.001.

Since our p-value is below our significance level of 0.05, we reject the null hypothesis. Our results suggest that the final model performs worse for recipes that take more than 30 minutes compared to recipes that take 30 minutes or less.

One possible explanation is that longer recipes involve more preparation and more opportunities for differences in cooking experience, which may make their ratings harder to predict using recipe characteristics alone. However, our permutation test does not establish the cause of the difference in model performance.
