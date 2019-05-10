Problem Set \#4
================
Experiments and Causality

``` r
# load packages 
library(foreign)
library(data.table)
```

# 1\. Potential Outcomes

1.  Make up a hypothetical schedule of potential outcomes for three
    Compliers and three Never-Takers where the ATE is positive but the
    CACE is negative. By ATE, we mean the average treatment effect for
    the entire population, including both compliers and never-takers.
    Note that we can never compute this ATE directly in practice,
    because we never observe both potential outcomes for any individual,
    especially for never-takers. That’s why this question requires you
    to provide a complete table of hypothetical potential outcomes for
    all six subjects.

2.  Suppose that an experiment were conducted on your pool of subjects.
    In what ways would the estimated CACE be informative or misleading?

3.  Which population is more relevant to study for future decision
    making: the set of Compliers, or the set of Compliers plus
    Never-Takers? Why?

# 2\. Turnout to Vote

Suppose that a researcher hires a group of canvassers to contact a set
of 1,000 voters randomly assigned to a treatment group. When the
canvassing effort concludes, the canvassers report that they
successfully contacted 500 voters in the treatment group, but the truth
is that they only contacted 250. When voter turnout rates are tabulated
for the treatment and control groups, it turns out that 400 of the 1,000
subjects in the treatment group voted, as compared to 700 of the 2,000
subjects in the control group (none of whom were contacted).

1.  If you believed that 500 subjects were actually contacted, what
    would your estimate of the CACE be?

2.  Suppose you learned that only 250 subjects were actually treated.
    What would your estimate of the CACE be?

3.  Do the canvassers’ exaggerated reports make their efforts seem more
    or less effective? Define effectiveness either in terms of the ITT
    or CACE. Why does the definition matter?

# 3\. Turnout in Dorms

Guan and Green report the results of a canvassing experiment conduced in
Beijing on the eve of a local election. Students on the campus of Peking
University were randomly assigned to treatment or control groups.
Canvassers attempted to contact students in their dorm rooms and
encourage them to vote. No contact with the control group was attempted.
Of the 2,688 students assigned to the treatment group, 2,380 were
contacted. A total of 2,152 students in the treatment group voted; of
the 1,334 students assigned to the control group, 892 voted. One aspect
of this experiment threatens to violate the exclusion restriction. At
every dorm room they visited, even those where no one answered,
canvassers left a leaflet encouraging students to vote.

``` r
library(foreign)
d <- read.dta("./data/Guan_Green_CPS_2006.dta")
d <- data.table(d)
d
```

    ##       turnout contact   dormid treat2
    ##    1:       0       0  1010101      0
    ##    2:       0       0  1010101      0
    ##    3:       0       0  1010101      0
    ##    4:       0       0  1010102      0
    ##    5:       0       0  1010102      0
    ##   ---                                
    ## 4020:       1       1 24033067      1
    ## 4021:       1       1 24033068      1
    ## 4022:       1       1 24033068      1
    ## 4023:       1       1 24033068      1
    ## 4024:       1       1 24033068      1

1.  Using the data set from the book’s website, estimate the ITT. First,
    estimate the ITT using the difference in two-group means. Then,
    estimate the ITT using a linear regression on the appropriate subset
    of data. *Heads up: There are two NAs in the data frame. Just
    na.omit to remove these rows.*

2.  Use randomization inference to test the sharp null hypothesis that
    the ITT is zero for all observations, taking into account the fact
    that random assignment was clustered by dorm room. Interpret your
    results – in particular, are you surprised at your result when you
    compare it to the p-value in part (a)? (This is a 2 point question,
    because there’s quite a bit of work here.)

3.  Assume that the leaflet had no effect on turnout. Estimate the CACE.
    Do this in two ways: First, estimate the CACE using means. Second,
    use some form of linear model to estimate this as well. If you use a
    2SLS, then report the standard errors and draw inference about
    whether contact had any causal effect among compliers.

# 4\. Why run a placebo?

Nickerson describes a voter mobilization experiment in which subjects
were randomly assigned to one of three conditions: a baseline group (no
contact was attempted); a treatment group (canvassers attempted to
deliver an encouragement to vote); and a placebo group (canvassers
attempted to deliver an encouragement to recycle). Based on the results
in the table below answer the following questions

| Treatment Assignment | Treated ? | N    | Turnout |
| -------------------- | --------- | ---- | ------- |
| Baseline             | No        | 2572 | 31.22%  |
| Treatment            | Yes       | 486  | 39.09%  |
| Treatment            | No        | 2086 | 32.74%  |
| Placebo              | Yes       | 470  | 29.79%  |
| Placebo              | No        | 2109 | 32.15%  |

**First** Use the information to make a table that has a full recovery
of this data. That is, make a `data.frame` or a `data.table` that will
have as many rows a there are observations in this data, and that would
fully reproduce the table above. (*Yes, this might seem a little
trivial, but this is the sort of “data thinking” that we think is
important.*)

1.  Estimate the proportion of Compliers by using the data on the
    Treatment group. Then compute a second estimate of the proportion of
    Compliers by using the data on the Placebo group. Are these sample
    proportions statistically significantly different from each other?
    Explain why you would not expect them to be different, given the
    experimental design. (Hint: ITT\_D means “the average effect of the
    treatment on the dosage of the treatment.” I.E., it’s the contact
    rate \(\alpha\) in the async).

2.  Do the data suggest that Never Takers in the treatment and placebo
    groups have the same rate of turnout? Is this comparison
    informative?

3.  Estimate the CACE of receiving the placebo. Is this estimate
    consistent with the substantive assumption that the placebo has no
    effect on turnout?

4.  Estimate the CACE of receiving the treatment using two different
    methods. First, use the conventional method of dividing the ITT by
    the ITT\_{D}. (This should be a treatment vs. control comparison.)

5.  Then, second, compare the turnout rates among the Compliers in both
    the treatment and placebo groups. Interpret the results.

6.  Based on what we talked about in class – that the rate of compliance
    determines whether one or another design is more efficient – given
    the compliance rate in this study, which design *should* provide a
    more efficient estimate of the treatment effect? If you want to
    review the specific paper that makes this claim, check out [this
    link](https://github.com/UCB-MIDS/experiments-causality/blob/master/readings/GerberGreenKaplanKern.2010.pdf).
    Does it?

<!--
These questions -- in the commented section -- are not mandatory 
but they are good to practice if you've got extra time. 

# Commented Question 1 

Determine the direction of bias in estimating the ATE for each of the following situations when we randomize at the individual level.  Do we over-estimate, or underestimate? Briefly but clearly explain your reasoning.

a. In the advertising example of Lewis and Reiley (2014), assume some treatment-group members are friends with control-group members.

b. Consider the police displacement example from the bulleted list in the introduction to FE 8, where we are estimating the effects of enforcement on crime.

c. Suppose employees work harder when you experimentally give them compensation that is more generous than they expected, that people feel resentful (and therefore work less hard) when they learn that their compensation is less than others, and that some treatment-group members talk to control group members.

d. When Olken (2007) randomly audits local Indonesian governments for evidence of corruption, suppose control-group governments learn that treatment-group governments are being randomly audited and assume they are likely to get audited too.

# Commented Question 2 
National surveys indicate that college roommates tend to have correlated weight. The more one roommate weights at the end of the freshman year, the more the other freshman roommate weights. On the other hand, researchers studying housing arrangements in which roommates are randomly paired together find no correlation between two roommates' weights at the end of their freshman year. *Explain how these two facts can be reconciled.*
-->

# 5\. Tetris FTW?

A doctoral student conducted an experiment in which she randomly varied
whether she ran or walked 40 minutes each morning. In the middle of the
afternoon over a period of 26 days she measured the following outcome
variables: (1) her weight; (2) her score in Tetris; (3) her mood on a
0-5 scale; (4) her energy; and (5) whether she got a question right on
the math GRE.

``` r
d <- read.dta("./data/Hough_WorkingPaper_2010.dta")
d <- data.table(d)
d
```

    ##     day run weight tetris mood energy appetite gre
    ##  1:   1   1     21  11092    3      3        0   1
    ##  2:   2   1     21  14745    3      1        2   0
    ##  3:   3   0     20  11558    3      3        0   1
    ##  4:   4   0     21  11747    3      1        1   1
    ##  5:   5   0     21  14319    2      3        3   1
    ##  6:   6   1     19   7126    3      2        0   1
    ##  7:   7   0     20  16067    3      4        0   0
    ##  8:   8   0     20   3939    3      2        0   1
    ##  9:   9   1     21  28230    4      2        0   0
    ## 10:  10   0     21  17396    4      4        1   1
    ## 11:  11   1     20  36152    1      4        0   0
    ## 12:  12   0     20  16567    4      4        1   1
    ## 13:  13   0     20     NA   NA     NA       NA  NA
    ## 14:  14   1     18  11853    4      2        0   1
    ## 15:  15   1     18  20433    4      2        2   1
    ## 16:  16   1     18  20701    3      4        0   0
    ## 17:  17   0     20     NA   NA     NA       NA   1
    ## 18:  18   1     19  17509    3      3        1   1
    ## 19:  19   0     21   9779    3      3        1   0
    ## 20:  20   0     22  18598    3      3        1   1
    ## 21:  21   1     20  36665    2      3        0   1
    ## 22:  22   0     21   8094    4      3        1   1
    ## 23:  23   1     19  48769    2      5        0   0
    ## 24:  24   1     20  22601    4      4        1   1
    ## 25:  25   1     19  37950    4      4        0   1
    ## 26:  26   1     20  56047    4      4        0   1
    ##     day run weight tetris mood energy appetite gre

1.  Suppose you were seeking to estimate the average effect of running
    on her Tetris score. Explain the assumptions needed to identify this
    causal effect based on this within-subjects design. Are these
    assumptions plausible in this case? What special concerns arise due
    to the fact that the subject was conducting the study, undergoing
    the treatments, and measuring her own outcomes?

2.  Estimate the effect of running today on Tetris score. What is the
    ATE?

3.  One way to lend credibility to with-subjects results is to verify
    the no-anticipation assumption. Construct a regression using the
    variable `run` to predict the `tetris` score *on the preceding day*.
    Presume that the randomization is fixed. Why is this a test of the
    no-anticipation assumption? Does a test for no-anticipation confirm
    this assumption?

4.  Now let’s use regression to put a standard error on our ATE estimate
    from part (b). Regress Tetris score on the the variable `run`, this
    time using the current rather than the future value of `run`. Is the
    impact on Tetris score statistically significant?

5.  If Tetris responds to exercise, one might suppose that energy levels
    and GRE scores would as well. Are these hypotheses borne out by the
    data?

6.  Suppose the student decides to publish her results on Tetris, since
    she finds those most interesting. In the paper she writes, she
    chooses to be concise by ignoring the data she collected on energy
    levels and GRE scores, since she finds those results less
    interesting. How might you criticize the student’s decision? What
    trap may she have fallen into?

7.  After submitting her paper to a journal, the student thinks of
    another hypothesis. What if running has a relatively long-lasting
    effect on Tetris scores? Perhaps both today’s running and
    yesterday’s running will affect Tetris scores. Run a regression of
    today’s Tetris score on both today’s `run` variable and yesterday’s
    `run` variable. How does your coefficient on running today compare
    with what you found in part (d)? How do you interpret this
    comparison?
