# Robust Optimization with Box Uncertainty and Budget

Firstly, you have to convert the problem in standard form.

For a more detailed explanation, see [cookbook for robust optimization, edxu](cookbook_edxu.pdf).

Secondly, construct the following parameters.

|Argument|Definition|Structure|
|---|---|---|
|`mat_a`|matrix A|`num` * `num_x`|
|`mat_b`|matrix B|`num` * `num_y`|
|`mat_a_bar`|mean value of matrix A with uncertainty|`num` * `num_x`|  
|`mat_a_hat`|box uncertainty of matrix A with uncertainty|`num` * `num_x`|   
|`mat_b_bar`|mean value of matrix B in constraints with uncertainty|`num` * `num_y`|
|`vec_b_bar`|mean value of vector b in constraints with uncertainty|`num` * 1|

Then, call the function to calculate:
```
RobustMilpBoxBudget(; num_x, num_y, vec_min_y, vec_max_y, vec_c, vec_f, vec_b, mat_a, mat_b,
    mat_a_bar, mat_a_hat, mat_b_bar, vec_b_bar, vec_gammaCap)
```