Developer Notes for OPEXUploader

The application consists of individual python packages and modules which can be run individually from the commandline.
First download the source code with `git clone https://github.com/QBI-Software/OPEXUploader.git` into a directory on your system.
Create a virtual environment, activate it and load the required libraries from the requirements.txt file.
You will most likely have to add the local project to the PYTHONPATH env - this can be added to your bash.rc
```
cd OPEXUploader
export PYTHONPATH=${PYTHONPATH}:.
python opexuploader/uploader.py --h
```

