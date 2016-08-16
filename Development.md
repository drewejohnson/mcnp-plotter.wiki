# IN DEVELOPMENT

## FMESH Plotter - 2D
A new command will allow the user to plot tallies generated using the `FMESH` routine. 
### USAGE
1. Enter `fmesh <xy/xz/yz> <name>` where `<xy/xz/yz>` is a doublet corresponding to the coordinate axes to select and
`<name>` is the name of the file found in the MCNP outputs directory
1. Code will plot the selected tally and axes 
1. After closing the figure, same prompt to save the figure or not

### ASSUMPTIONS
1. Only one tally style per output