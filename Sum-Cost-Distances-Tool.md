This tool calculates cost distances for each unique value within a chosen feature field and sums the result.

Inputs:
1. A feature dataset
1. A field of interest found within the feature dataset
1. A cost surface raster
1. An optional maximum cost distance
1. An optional Boolean flagging intermediate cost distance raster for deletion (just keep the sum)

Algorithm:
1. List unique values found with the field of interest in the input features dataset
1. Calculate a cost distance over the input cost surface raster for each of the unique values
1. Sum the resulting rasters
1. remove the individual cost distances if not required

