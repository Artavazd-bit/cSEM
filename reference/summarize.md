# Summarize model

**\[stable\]**

## Usage

``` r
summarize(
 .object = NULL, 
 .alpha  = 0.05,
 .ci     = NULL,
 ...
 )
```

## Arguments

- .object:

  An R object of class
  [cSEMResults](https://floschuberth.github.io/cSEM/reference/csem_results.md)
  resulting from a call to
  [`csem()`](https://floschuberth.github.io/cSEM/reference/csem.md).

- .alpha:

  An integer or a numeric vector of significance levels. Defaults to
  `0.05`.

- .ci:

  A vector of character strings naming the confidence interval to
  compute. For possible choices see
  [`infer()`](https://floschuberth.github.io/cSEM/reference/infer.md).

- ...:

  Further arguments to `summarize()`. Currently ignored.

## Value

An object of class `cSEMSummarize`. A `cSEMSummarize` object has the
same structure as the
[cSEMResults](https://floschuberth.github.io/cSEM/reference/csem_results.md)
object with a couple differences:

1.  Elements `$Path_estimates`, `$Loadings_estimates`,
    `$Weight_estimates`, `$Weight_estimates`, and
    `$Residual_correlation` are standardized data frames instead of
    matrices.

2.  Data frames `$Effect_estimates`, `$Indicator_correlation`, and
    `$Exo_construct_correlation` are added to `$Estimates`.

The data frame format is usually much more convenient if users intend to
present the results in e.g., a paper or a presentation.

## Details

The summary is mainly focused on estimated parameters. For quality
criteria such as the average variance extracted (AVE), reliability
estimates, effect size estimates etc., use
[`assess()`](https://floschuberth.github.io/cSEM/reference/assess.md).

If `.object` contains resamples, standard errors, t-values and p-values
(assuming estimates are standard normally distributed) are printed as
well. By default the percentile confidence interval is given as well.
For other confidence intervals use the `.ci` argument. See
[`infer()`](https://floschuberth.github.io/cSEM/reference/infer.md) for
possible choices and a description.

## See also

[csem](https://floschuberth.github.io/cSEM/reference/csem.md),
[`assess()`](https://floschuberth.github.io/cSEM/reference/assess.md),
[cSEMResults](https://floschuberth.github.io/cSEM/reference/csem_results.md),
[`exportToExcel()`](https://floschuberth.github.io/cSEM/reference/exportToExcel.md)

## Examples

``` r
## Take a look at the dataset
#?threecommonfactors

## Specify the (correct) model
model <- "
# Structural model
eta2 ~ eta1
eta3 ~ eta1 + eta2

# (Reflective) measurement model
eta1 =~ y11 + y12 + y13
eta2 =~ y21 + y22 + y23
eta3 =~ y31 + y32 + y33
"

## Estimate
res <- csem(threecommonfactors, model, .resample_method = "bootstrap", .R = 40)

## Postestimation
res_summarize <- summarize(res)
res_summarize
#> ________________________________________________________________________________
#> ----------------------------------- Overview -----------------------------------
#> 
#>  General information:
#>  ------------------------
#>  Estimation status                  = Ok
#>  Number of observations             = 500
#>  Weight estimator                   = PLS-PM
#>  Inner weighting scheme             = "path"
#>  Type of indicator correlation      = Pearson
#>  Path model estimator               = OLS
#>  Second-order approach              = NA
#>  Type of path model                 = Linear
#>  Disattenuated                      = Yes (PLSc)
#> 
#>  Resample information:
#>  ---------------------
#>  Resample method                    = "bootstrap"
#>  Number of resamples                = 40
#>  Number of admissible results       = 40
#>  Approach to handle inadmissibles   = "drop"
#>  Sign change option                 = "none"
#>  Random seed                        = -157068992
#> 
#>  Construct details:
#>  ------------------
#>  Name  Modeled as     Order         Mode      
#> 
#>  eta1  Common factor  First order   "modeA"   
#>  eta2  Common factor  First order   "modeA"   
#>  eta3  Common factor  First order   "modeA"   
#> 
#> ----------------------------------- Estimates ----------------------------------
#> 
#> Estimated path coefficients:
#> ============================
#>                                                              CI_percentile   
#>   Path           Estimate  Std. error   t-stat.   p-value         95%        
#>   eta2 ~ eta1      0.6713      0.0414   16.2100    0.0000 [ 0.6084; 0.7438 ] 
#>   eta3 ~ eta1      0.4585      0.0895    5.1247    0.0000 [ 0.3554; 0.6491 ] 
#>   eta3 ~ eta2      0.3052      0.0970    3.1470    0.0016 [ 0.0876; 0.4445 ] 
#> 
#> Estimated loadings:
#> ===================
#>                                                              CI_percentile   
#>   Loading        Estimate  Std. error   t-stat.   p-value         95%        
#>   eta1 =~ y11      0.6631      0.0397   16.7203    0.0000 [ 0.5978; 0.7335 ] 
#>   eta1 =~ y12      0.6493      0.0323   20.0984    0.0000 [ 0.5821; 0.6953 ] 
#>   eta1 =~ y13      0.7613      0.0355   21.4340    0.0000 [ 0.7157; 0.8529 ] 
#>   eta2 =~ y21      0.5165      0.0622    8.2998    0.0000 [ 0.3822; 0.6019 ] 
#>   eta2 =~ y22      0.7554      0.0354   21.3220    0.0000 [ 0.6840; 0.8207 ] 
#>   eta2 =~ y23      0.7997      0.0346   23.1296    0.0000 [ 0.7504; 0.8804 ] 
#>   eta3 =~ y31      0.8223      0.0344   23.9176    0.0000 [ 0.7667; 0.8862 ] 
#>   eta3 =~ y32      0.6581      0.0380   17.3072    0.0000 [ 0.5835; 0.7100 ] 
#>   eta3 =~ y33      0.7474      0.0343   21.7984    0.0000 [ 0.6964; 0.8152 ] 
#> 
#> Estimated weights:
#> ==================
#>                                                              CI_percentile   
#>   Weight         Estimate  Std. error   t-stat.   p-value         95%        
#>   eta1 <~ y11      0.3956      0.0230   17.1821    0.0000 [ 0.3500; 0.4301 ] 
#>   eta1 <~ y12      0.3873      0.0153   25.3720    0.0000 [ 0.3567; 0.4117 ] 
#>   eta1 <~ y13      0.4542      0.0188   24.1900    0.0000 [ 0.4235; 0.4902 ] 
#>   eta2 <~ y21      0.3058      0.0319    9.5853    0.0000 [ 0.2363; 0.3495 ] 
#>   eta2 <~ y22      0.4473      0.0222   20.1779    0.0000 [ 0.4107; 0.4886 ] 
#>   eta2 <~ y23      0.4735      0.0209   22.6043    0.0000 [ 0.4422; 0.5158 ] 
#>   eta3 <~ y31      0.4400      0.0188   23.3561    0.0000 [ 0.4083; 0.4810 ] 
#>   eta3 <~ y32      0.3521      0.0187   18.7959    0.0000 [ 0.3070; 0.3849 ] 
#>   eta3 <~ y33      0.3999      0.0146   27.3223    0.0000 [ 0.3721; 0.4337 ] 
#> 
#> ------------------------------------ Effects -----------------------------------
#> 
#> Estimated total effects:
#> ========================
#>                                                               CI_percentile   
#>   Total effect    Estimate  Std. error   t-stat.   p-value         95%        
#>   eta2 ~ eta1       0.6713      0.0414   16.2100    0.0000 [ 0.6084; 0.7438 ] 
#>   eta3 ~ eta1       0.6634      0.0375   17.7121    0.0000 [ 0.5998; 0.7217 ] 
#>   eta3 ~ eta2       0.3052      0.0970    3.1470    0.0016 [ 0.0876; 0.4445 ] 
#> 
#> Estimated indirect effects:
#> ===========================
#>                                                                  CI_percentile   
#>   Indirect effect    Estimate  Std. error   t-stat.   p-value         95%        
#>   eta3 ~ eta1          0.2049      0.0667    3.0719    0.0021 [ 0.0590; 0.3147 ] 
#> ________________________________________________________________________________

# Extract e.g. the loadings
res_summarize$Estimates$Loading_estimates
#>          Name Construct_type  Estimate    Std_err   t_stat       p_value
#> 1 eta1 =~ y11  Common factor 0.6630699 0.03965667 16.72026  9.330761e-63
#> 2 eta1 =~ y12  Common factor 0.6492779 0.03230489 20.09844  7.615245e-90
#> 3 eta1 =~ y13  Common factor 0.7613458 0.03552049 21.43399 6.441497e-102
#> 4 eta2 =~ y21  Common factor 0.5164548 0.06222474  8.29983  1.042603e-16
#> 5 eta2 =~ y22  Common factor 0.7553877 0.03542760 21.32201 7.094333e-101
#> 6 eta2 =~ y23  Common factor 0.7996637 0.03457316 23.12961 2.332314e-118
#> 7 eta3 =~ y31  Common factor 0.8222773 0.03437955 23.91763 2.007833e-126
#> 8 eta3 =~ y32  Common factor 0.6580689 0.03802292 17.30716  4.153698e-67
#> 9 eta3 =~ y33  Common factor 0.7474241 0.03428808 21.79836 2.404555e-105
#>   CI_percentile.95%L CI_percentile.95%U
#> 1          0.5978372          0.7334523
#> 2          0.5821321          0.6952677
#> 3          0.7156849          0.8529348
#> 4          0.3821658          0.6019106
#> 5          0.6840176          0.8207290
#> 6          0.7504431          0.8803506
#> 7          0.7667371          0.8862092
#> 8          0.5835079          0.7099848
#> 9          0.6964394          0.8151669

## By default only the 95% percentile confidence interval is printed. User
## can have several confidence interval computed, however, only the first
## will be printed.

res_summarize <- summarize(res, .ci = c("CI_standard_t", "CI_percentile"), 
                           .alpha = c(0.05, 0.01))
res_summarize
#> ________________________________________________________________________________
#> ----------------------------------- Overview -----------------------------------
#> 
#>  General information:
#>  ------------------------
#>  Estimation status                  = Ok
#>  Number of observations             = 500
#>  Weight estimator                   = PLS-PM
#>  Inner weighting scheme             = "path"
#>  Type of indicator correlation      = Pearson
#>  Path model estimator               = OLS
#>  Second-order approach              = NA
#>  Type of path model                 = Linear
#>  Disattenuated                      = Yes (PLSc)
#> 
#>  Resample information:
#>  ---------------------
#>  Resample method                    = "bootstrap"
#>  Number of resamples                = 40
#>  Number of admissible results       = 40
#>  Approach to handle inadmissibles   = "drop"
#>  Sign change option                 = "none"
#>  Random seed                        = -157068992
#> 
#>  Construct details:
#>  ------------------
#>  Name  Modeled as     Order         Mode      
#> 
#>  eta1  Common factor  First order   "modeA"   
#>  eta2  Common factor  First order   "modeA"   
#>  eta3  Common factor  First order   "modeA"   
#> 
#> ----------------------------------- Estimates ----------------------------------By default, only one confidence interval supplied to `.ci` is printed.
#> Use `xxx` to print all confidence intervals (not yet implemented).
#> 
#> 
#> 
#> Estimated path coefficients:
#> ============================
#>                                                              CI_standard_t   
#>   Path           Estimate  Std. error   t-stat.   p-value         99%        
#>   eta2 ~ eta1      0.6713      0.0414   16.2100    0.0000 [ 0.5676; 0.7817 ] 
#>   eta3 ~ eta1      0.4585      0.0895    5.1247    0.0000 [ 0.2021; 0.6647 ] 
#>   eta3 ~ eta2      0.3052      0.0970    3.1470    0.0016 [ 0.0792; 0.5807 ] 
#> 
#> Estimated loadings:
#> ===================
#>                                                              CI_standard_t   
#>   Loading        Estimate  Std. error   t-stat.   p-value         99%        
#>   eta1 =~ y11      0.6631      0.0397   16.7203    0.0000 [ 0.5628; 0.7678 ] 
#>   eta1 =~ y12      0.6493      0.0323   20.0984    0.0000 [ 0.5615; 0.7285 ] 
#>   eta1 =~ y13      0.7613      0.0355   21.4340    0.0000 [ 0.6616; 0.8453 ] 
#>   eta2 =~ y21      0.5165      0.0622    8.2998    0.0000 [ 0.3639; 0.6857 ] 
#>   eta2 =~ y22      0.7554      0.0354   21.3220    0.0000 [ 0.6736; 0.8568 ] 
#>   eta2 =~ y23      0.7997      0.0346   23.1296    0.0000 [ 0.6998; 0.8786 ] 
#>   eta3 =~ y31      0.8223      0.0344   23.9176    0.0000 [ 0.7307; 0.9085 ] 
#>   eta3 =~ y32      0.6581      0.0380   17.3072    0.0000 [ 0.5630; 0.7597 ] 
#>   eta3 =~ y33      0.7474      0.0343   21.7984    0.0000 [ 0.6610; 0.8383 ] 
#> 
#> Estimated weights:
#> ==================
#>                                                              CI_standard_t   
#>   Weight         Estimate  Std. error   t-stat.   p-value         99%        
#>   eta1 <~ y11      0.3956      0.0230   17.1821    0.0000 [ 0.3403; 0.4594 ] 
#>   eta1 <~ y12      0.3873      0.0153   25.3720    0.0000 [ 0.3484; 0.4273 ] 
#>   eta1 <~ y13      0.4542      0.0188   24.1900    0.0000 [ 0.4044; 0.5015 ] 
#>   eta2 <~ y21      0.3058      0.0319    9.5853    0.0000 [ 0.2278; 0.3928 ] 
#>   eta2 <~ y22      0.4473      0.0222   20.1779    0.0000 [ 0.3942; 0.5088 ] 
#>   eta2 <~ y23      0.4735      0.0209   22.6043    0.0000 [ 0.4114; 0.5198 ] 
#>   eta3 <~ y31      0.4400      0.0188   23.3561    0.0000 [ 0.3891; 0.4865 ] 
#>   eta3 <~ y32      0.3521      0.0187   18.7959    0.0000 [ 0.3050; 0.4018 ] 
#>   eta3 <~ y33      0.3999      0.0146   27.3223    0.0000 [ 0.3628; 0.4385 ] 
#> 
#> ------------------------------------ Effects -----------------------------------
#> 
#> Estimated total effects:
#> ========================
#>                                                               CI_standard_t   
#>   Total effect    Estimate  Std. error   t-stat.   p-value         99%        
#>   eta2 ~ eta1       0.6713      0.0414   16.2100    0.0000 [ 0.5676; 0.7817 ] 
#>   eta3 ~ eta1       0.6634      0.0375   17.7121    0.0000 [ 0.5589; 0.7526 ] 
#>   eta3 ~ eta2       0.3052      0.0970    3.1470    0.0016 [ 0.0792; 0.5807 ] 
#> 
#> Estimated indirect effects:
#> ===========================
#>                                                                  CI_standard_t   
#>   Indirect effect    Estimate  Std. error   t-stat.   p-value         99%        
#>   eta3 ~ eta1          0.2049      0.0667    3.0719    0.0021 [ 0.0500; 0.3948 ] 
#> ________________________________________________________________________________

# Extract the loading including both confidence intervals
res_summarize$Estimates$Path_estimates
#>          Name Construct_type  Estimate    Std_err    t_stat      p_value
#> 1 eta2 ~ eta1  Common factor 0.6713334 0.04141484 16.209971 4.287687e-59
#> 2 eta3 ~ eta1  Common factor 0.4585068 0.08946975  5.124713 2.979917e-07
#> 3 eta3 ~ eta2  Common factor 0.3051511 0.09696666  3.146970 1.649721e-03
#>   CI_standard_t.99%L CI_standard_t.99%U CI_standard_t.95%L CI_standard_t.95%U
#> 1         0.56755142          0.7817256          0.5932696          0.7560075
#> 2         0.20205426          0.6647413          0.2576139          0.6091816
#> 3         0.07920119          0.5806580          0.1394163          0.5204428
#>   CI_percentile.99%L CI_percentile.99%U CI_percentile.95%L CI_percentile.95%U
#> 1         0.60621718          0.7527580         0.60844575          0.7437567
#> 2         0.33509495          0.7104676         0.35542598          0.6490862
#> 3         0.07347153          0.4517349         0.08764323          0.4444876
```
