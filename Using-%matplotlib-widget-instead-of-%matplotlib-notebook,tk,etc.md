[Matplotlib](https://matplotlib.org/) supports specifying a [backend](https://matplotlib.org/stable/users/explain/backends.html) for rendering matplotlib graphs through the use a ```%matplotlib <backend>``` line [magic](https://ipython.readthedocs.io/en/stable/interactive/magics.html#magic-matplotlib). Most of these implementations will shell out to an interactive window when plotting.

Some of the backend options do not work always work well in VS code. 

VS code should work with these two options (has been thoroughly tested):

- ```%matplotlib inline``` - This is the default and will render images as PNGs
- ```%matplotlib widget``` - This generates an ipywidget that renders plots in a control. Multiple plots and zooming are supported. For more information see the [README](https://github.com/matplotlib/ipympl)

VS code may sometimes work with these options (has been tried at least once):

- ```%matplotlib qt5```


VS code hangs with these options:

- ```%matplotlib tk```

VS code does nothing with these options:

- ```%matplotlib notebook```
