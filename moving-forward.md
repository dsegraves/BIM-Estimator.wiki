BIM-Estimator ideas for future development:

the tool needs to be split into two pieces to become more effective and nimble:  A revit API tool to assign the RSmeans data to Revit Elements and a dynamo file to visualize the cost natively in dynamo.  

Basic workflows for the two parts:

1. RSmeans data reduced to a tab delimited text file for revit to access (potentially just assembly code, description, unit of measurement, and cost)>a revit api tool to map these values to revit objects>assign revit type parameters of assembly code, cost, and unit of measurement>use these params to generate the cost of per instances of revit elements as an instance parameter.

at this point you would have cost data on whatever elements you choose to map.  This data would be natively schedulable in revit for further manipulation.  This will remove the need for dynamo to access the massive RSmeans database.

2. Dynamo has a selection based or filterable input of revit objects>pull the individual cost value (already generated with the mapper)>pull geometry>generate native dynamo geometry of revit geometry> apply cost value to dynamo geometry for graphic visualization of cost within dynamo.  

using native dynamo geometry (I think) will reduce the load on dynamo with respect to visualization.  By reducing dynamo's role to  pulling limited info from revit objects and manipulating color we should have a more instantaneous update as changes are made within revit
