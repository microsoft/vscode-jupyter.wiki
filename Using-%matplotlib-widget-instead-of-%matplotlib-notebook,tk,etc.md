[Matplotlib](https://matplotlib.org/) supports specifying a [renderer](https://ipython.readthedocs.io/en/stable/interactive/magics.html#magic-matplotlib) in a notebook cell. Most of these implementations will shell out to an interactive window when plotting.

Some of the interactive options do not work within in VS code. 

As of right now, the best option is to use ```%matplotlib widget```, which embeds an html based control into the VS code notebook.