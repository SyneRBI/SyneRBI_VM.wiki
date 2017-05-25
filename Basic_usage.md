# Using VirtualBox
The main VirtualBox documentation is [here](https://www.virtualbox.org/wiki/End-user_documentation). Hopefully it's
rather straightforward however. For instance, once the machine is running, you can use the "View" menu
to set a scale factor if the font is too large or too small, and that you can resize the window. This should resize your Ubuntu desktop accordingly.

# Gnome 3
Our current VM is based on Ubuntu 16.04 using the [Gnome3](https://www.gnome.org/gnome-3/) window manager. This might
be somewhat unfamiliar to you. The main thing to note is the "Activities" at the top-left of the screen. Click that to be able to switch between applications or launch a new one, for instance by typing its name in the search box (e.g. "terminal").

We ship the VM with a minimal set of applications. If you want, you can expand this considerably by typing

     sudo apt-get install ubuntu-gnome-desktop

# Running SIRF
We need 2 things: the gadgetron server needs to run, and we need a python client.
## Starting gadgetron
Open a terminal and type

    gadgetron

and leave this running.

## Python from the command line
Open another terminal and type for instance
```bash
cd $SIRF_PATH
cd examples/Python/MR
ls
python fully_sampled_recon.py
```
or to get some help
```bash
python fully_sampled_recon.py --help
```

## Using Spyder
You will want to see what the demos are doing. The easiest way is to use [Spyder](https://pythonhosted.org/spyder/#). You can start this from a terminal like this
```bash
cd $SIRF_PATH
cd examples/Python/MR
spyder fully_sampled_recon.py&
```
You should then be able to get going by using the menus etc. More information is on 
http://www.southampton.ac.uk/~fangohr/blog/spyder-the-python-ide.html from which we quote some text here:

Useful shortcuts in the Spyder editor (these are in Windows-style, including the usual copy-paste shortcuts Left-CTRL-C and Left-CTRL-V):
- `F9` executes the currently highlighted code.
- `LEFT-CTRL + <RETURN>` executes the current cell (menu entry Run -> Run cell). A cell is defined as the code between two lines which start with the agreed tag #%%.
- `SHIFT + <RETURN>` executes the current cell and advances the cursor to the next cell (menu entry Run -> Run cell and advance).
- `TAB` tries to complete the word/command you have just typed.

The Spyder Integrated Development Environment (IDE) has of course lots of parameters which you can tune to your liking. The main setting that you might want to change is if the graphics are generated “inline” in the iPython console, or as separate windows. Go to Tools > Preferences > iPython console > Graphics > Graphics backend. Change from “inline” to “automatic” if you prefer the separate windows or vice versa.

## Basic Python info

Here is some suggested material on Python (ordered from easy to quite time-consuming).

- The official Python tutorial. Just read Section 1, 3, a bit of 4 and a tiny bit of 6.
https://docs.python.org/2/tutorial/
- Examples for matplotlib, the python module that allows you to make plots almost like in MATLAB
https://github.com/patvarilly/dihub-python-for-data-scientists-2015/blob/master/notebooks/02_Matplotlib.ipynb
- You could read bits and pieces of Python the Hard Way
http://learnpythonthehardway.org/book/index.html
- Google has an online class on Python for those who know some programming. This goes quite in depth and covers 2 days.
https://developers.google.com/edu/python/?csw=1

One thing which might surprise you that in Python indentation is important. You would write for instance
```Python
for z in range(0,image.shape[0]):
   plt.figure()
   plt.imshow(image[z,:,:])
# now do something else
```

