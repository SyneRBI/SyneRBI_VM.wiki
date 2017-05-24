Generic installation instructions can be found [in our INSTALL.md](https://github.com/CCPPETMR/CCPPETMR_VM/blob/master/INSTALL.md).

A few extra notes:
* If your VirtualBox is too old, you might experience problems with networking etc. Please use at least 5.0.40.
* VirtualBox uses "Guest Additions". These need to be in-sync with your VirtualBox version. At first installation, and whenever you upgrade your VirtualBox, please type the following in a terminal.
```
   sudo /home/sirfuser/devel/CCPPETMR_VM/scripts/update_VGA.sh
```