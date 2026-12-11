---
name: review-random-forest-analysis
description: Review a random forest classification analysis in R or Python (data preparation, fitting settings, evaluation and interpretation) and improve its plots and tables without changing the analysis; fit or tune only when asked. Use whenever someone shares random forest code, saved predictions, confusion matrices, importance plots or result tables to check, especially when rows are grouped by participant, patient or site.
metadata:
  version: "3.1"
---

# Review my random forest outputs

I will send you my R or Python code, saved results, and the figures or tables I want checked. Use those files to identify the outcome, predictors, what one row represents, and any participant or other group IDs. Ask me when something needed for the review is missing, or confirm the scope with me if I have not specified which figures and tables to check. The same process should work on other classification datasets.

## What you may change

Keep my data preparation, splits, model settings, selection rule and predictions as they are. You may improve the plotting and table code. Save new versions beside the originals. If you find a problem with the analysis itself, explain it first and let me decide what to change. Only fit or tune a model when I ask you to follow my plan.

## Work through the analysis

Start with the data preparation. Check the class counts, missing values, excluded rows and category coding against my code. Look for outcome labels or IDs that have accidentally become predictors. Any transformation learned from data, as well as any class resampling (such as down-sampling or up-sampling), must be fitted or applied within the training split only. There is no need to add scaling just because predictors have different ranges.

For fitting, use my initial code and agreed plan. Read the settings from the code that produced the saved results and record them: package version, number of trees, variables tried at each split, tree-size limits, sampling, class weights, class resampling, and seed, including defaults the code relies on. Explain the effects of these settings, using the package's parameter names. For imbalanced classes, note whether class weights (`class.weights`) or a probability forest (`probability = TRUE` in `ranger` or `predict_proba` in `scikit-learn`) with posterior prior reweighting or inner-CV threshold tuning would be a cleaner alternative to training down-sampling. When a run is requested, fit on training data only. If tuning is planned, compare the agreed settings with cross-validation inside the training data, preserving any group separation. Apply my chosen metric and selection rule. After tuning, refit the selected forest on the full training set. With nested or leave-one-group-out evaluation, do this inside each outer training fold. When inner scores are close across candidates, note or check prediction stability across tree counts (for example, comparing the tuning tree count with the final tree count). Save the fitted model, package version, parameters, seed, candidate scores and failures. Keep the final test out of this process.

For evaluation, work from the saved predictions where possible and recalculate the metrics I chose. Label training, cross-validation, OOB and final-test scores separately. When the question concerns new participants, verify that participants are separated in the relevant splits. Ordinary row-bootstrap OOB scores can still involve other rows from the same person. Keep the final test out of tuning. Check class order, confusion-matrix axes, counts, percentages and metric averaging. Note how any difference between training and test class proportions (for example, from down-sampling) can affect precision and recall, and note whether posterior reweighting or threshold adjustment was tested as a sensitivity check. A score pooled over rows need not equal an average over participants. Spread across people or trees is not automatically a confidence interval.

For interpretation, compare each caption with the numbers behind it. Identify how feature importance was calculated and on which data. Many-valued predictors can be favored by impurity importance; correlated columns can complicate the ranking. When predictors fall into correlated feature or channel groups and rows are grouped by participant, prefer grouped permutation importance computed on held-out participants over in-bag impurity or row-bootstrap OOB importance. A high importance value does not establish a causal effect. Flag claims the results cannot support and suggest a small wording correction.

## Make the outputs readable

Use legible text, labeled axes, known units and a legend that leaves the data visible. Keep class order, colors and rounding consistent across outputs. Include a cue besides color. Show only parameter settings that were evaluated, with the metric and validation scheme stated. Do not draw a continuous trend through unrelated settings. Label the importance method and data split. Quantitative bars should start at zero; disclose a shortened axis on a line plot.

Compare table totals and plotted values with the source results. Keep the underlying rows and values unchanged. Note rounding or a verified copying error. Ask before filtering, regrouping, adding an importance calculation or estimating uncertainty. Render the outputs if possible and look for clipped labels or overlapping text.

## Send back

Give me the original and revised outputs, the plotting or table code, and a brief explanation of each change. Separate numerical problems from presentation changes and questions I still need to answer. Record which inputs and skill version you used. Mark checks you could not perform.
