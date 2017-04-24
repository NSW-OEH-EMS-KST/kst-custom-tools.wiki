This tool calculates cost distances for each unique value within a chosen feature field and sums the result.

Algorithm:
1. List unique values found with the field of interest in the input features dataset
1. Calculate a cost distance over the input cost surface raster for each of the unique values
1. Sum the resulting rasters, any null cells being given a value of 0
1. Remove the individual cost distances if option enabled by user
