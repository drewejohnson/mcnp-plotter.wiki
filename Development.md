# IN DEVELOPMENT

## FMESH Plotter - 2D
A new command will allow the user to plot tallies generated using the `FMESH` routine. 
### USAGE
1. Enter `fmesh <mode> <name> <xy/xz/yz>` where `<xy/xz/yz>` is a doublet corresponding to the coordinate axes to select,
`<name>` is the name of the file found in the MCNP outputs directory, and `<mode>` is contour or surface plot. 
Coordinate doublet is optional, as method defaults to xy plotting

1. Code will plot the selected tally and axes 
1. After closing the figure, same prompt to save the figure or not

### ASSUMPTIONS
1. Only one tally style per output

# Future Features
1. Plot several keff cycle results on the same graph
1. Plot fmesh tally results in three dimensions