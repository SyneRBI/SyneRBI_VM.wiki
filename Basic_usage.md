# Using VirtualBox
The main VirtualBox documentation is [here](https://www.virtualbox.org/wiki/End-user_documentation). Hopefully it's
rather straightforward however. A few things is that once the machine is running, you can use the "View" menu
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
You should then be able to get going by using the menus etc.

