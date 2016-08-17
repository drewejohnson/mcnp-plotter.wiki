## Install Notes

As mentioned on the homepage, this project will plot everything using [Matplotlib](http://matplotlib.org/) so you're going to need that installed. I'm working on making some functions work without Matplotlib and Numpy, but for the time being, those are required. They're great modules to have anyways! Follow the [Matplotlib Installation Instructions](http://matplotlib.org/users/installing.html) to install the necessary modules to get running. Numpy will be installed along the way, kind of a two-birds-one-stone situation.

This code is written for Python 3.5, taking advantage of the `format()` method of printing. You can download that here [https://www.python.org/downloads/release/python-352/](Python 3.5.2 Download) in your preferred method.

## Running the Code
### File Setup
In order to run properly,`mcnp-plotter` assumes a directory structure as described below:

1. Save all three `.py` files into the same folder - `main` for example
1. Create a folder to store files (usually relating to some test like effect of changing material) - `main/demo`
1. Save all the mcnp output files into one folder - `main/demo/mcnp_o`
1. Create two additional folders for saving results - `main/demo/csv` and `main/demo/figs'
1. List all of the mcnp outputs you want processed in `main/demo/outputs.txt`
1. Execute `main/mcplotter.py` however you run python files

You should be up and running now! In the future, I will include some routines that require only the `mcnp_o` folder and `outputs.txt` files to be present, and the other remaining folders will be created but that's a task for another day. The directory names are listed towards the top of `mcplotter.py` as mpath, cpath, and fpath and can be changed to fit your environment.

## Saving Figures
One of the cool things this code can do is automatically save all the figures generated. After running a routine to plot, for example, the YX results from an FMESH tally, the sweet figure will pop up

![alt text](https://github.com/drewejohnson/mcnp-plotter/blob/master/demo/figs/demo-yxcontfmesh.png "FMESH YX Results")

If the figure is to your liking, the mcplot terminal will prompt you with the option to save the figure. If you enter `y` as your answer, the figure will be saved to `main/demo/figs/<filename>-contfmesh.pdf`, where `<filename>` is the name of the file that spawned the plotting of this figure. 

However, you can choose to change the name of the figure, or the extension. PDF was chosen because LATEX, but PNG is also supported. When prompted to save the figure, enter `yes as demo-.png` and some cool stuff will happen.
1. The figure will automatically be saved as a PNG figure
1. The file will be given the prefix `demo-` before all the plot names.

This allows you to plot the same results for different runs without having to worry about saving over the same file or forgetting what figure came from what run. Furthermore, in the case of the `plot summary` function, where multiple plots are generated, all the plots will have the same prefix to be kept together.