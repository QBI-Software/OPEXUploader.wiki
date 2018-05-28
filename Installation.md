# Installation Instructions

## Instructions for Windows (v7, v10)

1. Download and double-click on MSI.  
2. Accept warning and select directory for installation
3. Further releases will automatically uninstall old versions

## Instructions for Installation on Mac OSX v10.10+

1. Download and open DMG file
1. Drag opexuploader.app to Applications
1. Find icon in Launchpad and double-click to open

## Instructions for Installation on Centos 7

**Note, it is recommended to just use commandline on Linux OS as the GTK libraries may not be properly supported to provide the GUI - see Developer Notes for more info**

1. Clone repository with `git clone https://github.com/QBI-Software/OPEXUploader.git`
1. Create a virtualenv (Python2.7) with `virtualenv venv`
1. Activate virtualenv with `source venv/bin/activate`
1. Change into Project directory with `cd OPEXUploader`
1. The app uses wxPython which can be found at: https://extras.wxpython.org/wxPython4/extras/linux/gtk3/centos-7/
However you may need to first install libgtk3 and libnotify (if not already installed) - this requires sudo
```
sudo yum install libgtk-3.so.0 libnotify.so.4
pip install -U -f https://extras.wxpython.org/wxPython4/extras/linux/gtk3/centos-7/wxPython-4.0.1-cp27-cp27mu-linux_x86_64.whl wxPython
pip install -r requirements.txt
```
1. Run the app with `python uploader_app.py`
