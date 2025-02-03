In a randomized trial, if a continuous quantity can be measured at baseline and after treatment, then you can use that quantity to define an outcome as either:

1. The post-treatment value of the quantity.
2. The change from baseline of that quantity (i.e., post-treatment minus baseline).

If the treatment effect will be estimated using a linear model (i.e., as a mean difference between treatment groups), then both outcome definitions estimate the same treatment effect (this is explained in more detail below).

## Why use the change from baseline definition?

You may want to use the change from baseline definition to remove the participant-level effect of the baseline value on the post-treatment value (roughly speaking, each participant is their own control). This can lead to a more precise estimate of treatment effect.

## Should the analysis adjust for the baseline value?

Whichever definition is used, the [EMA guidelines on adjustment](https://www.ema.europa.eu/en/documents/scientific-guideline/guideline-adjustment-baseline-covariates-clinical-trials_en.pdf) recommend including the baseline value of the quantity as a covariate in the analysis that estimates treatment effect (i.e., the analysis should be adjusted for the baseline value). The corresponding [FDA guidelines on adjustment](https://www.fda.gov/media/148910/download) recommend including "prognostic" baseline covariates, and allow adjustment for baseline values of a quantity used to define a change from baseline outcome.

## How should I describe the effect measure?

Whichever outcome definition is used, describe the effect measure as a mean difference in the quantity. For example, if the quantity is bodyweight, you should describe the effect measure as a mean difference in bodyweight.

Some people describe the effect measure for a randomized trial that uses a change from baseline outcome as a "difference in difference". However, the term ["difference in difference<u>**s**</u>"](https://en.wikipedia.org/wiki/Difference_in_differences) is used to describe a method used in nonrandomized studies, so it is probably sensible to avoid using the term in the context of randomized trials. The term "difference in difference" probably makes it unnecessarily hard for many people to understand what is being estimated by a trial that defines a change from baseline outcome. It is probably sensible to distinguish between the _estimand_ (what is to be estimated — i.e., a mean difference) from the _estimator_ (how the estimand is estimated — i.e., unadjusted or adjusted linear model applied to an outcome that may or may not be a change from baseline).

## Why do the two definitions estimate the same treatment effect?

Consider the outcome for a participant randomized to the intervention arm, and their potential outcome had they been randomized to the control arm. We will denote the baseline value as $y_1$ and the post-treatment value as $y_2 = y_1 + d$ (where $d$ is the baseline to post-treatment change), and the treatment effect as $t$. The following table summarizes the two outcomes for the participant and the treatment effect estimated by a linear model for the two outcome definitions. The table shows two equivalent rows for the change from baseline definition, one in which the post-treatment value is written simply as $y_2$, and one in which it is written as $y_1+d$. 

| Outcome definition   | Intervention arm outcome | Control arm outcome | Treatment effect                                    |
| :------------------- | :----------------------- | :------------------ | :---------------------------------------------------|
| Post-treatment value | $y_2 + t$                | $y_2$               | $y_2 + t - y_2 = t$                                 |
| Change from baseline | $(y_2 - y_1) + t$        | $y_2 - y_1$         | $(y_2 - y_1) + t - (y_2 - y_1) = t$                 |
| (equivalently)       | $((y_1 + d) - y_1) + t$  | $(y_1 + d) - y_1$   | $((y_1 + d) - y_1) + t - ((y_1 + d) - y_1) = t$     |

Notice that, whichever definition is used, the treatment effect is $t$. The treatment effect $t$ has the same interpretation for both definitions of the outcome.