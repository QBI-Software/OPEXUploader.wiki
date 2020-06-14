# Developer Notes for OPEXUploader

## Environment

Although Python is easily editable in a plain text editor, this application has a number of modules and thus it is strongly recommended to use an IDE such as Pycharm (https://www.jetbrains.com/pycharm/download/ - a free academic licence is available with your UQ email).  

+ This application is stuck using Python 2.7 until the pyxnat lib is updated so ensure this is also installed from https://www.python.org/downloads/ 
+ On MacOSX, a system Python2.7 is installed but don't use this so reinstall another one for development. 
+ Ensure Python is added to PYTHONPATH environment variables on installation.

## Set up the project 

### Using PyCharm

1. Open a new project in PyCharm and select the option to download the source code, enter: `https://github.com/QBI-Software/OPEXUploader.git` and Create.
2. In PyCharm, select File->Settings then locate 'Project: xxx' -> Project Interpreter.  If no Python has been set, select it from the dropdown, if necessary, click the '+' to add it from your system.  It is recommended to create a virtual environment - so select this option from the sidemenu, give it a name and create.  
3. It will not have any libraries to begin with so wait until PyCharm indexing is done then click 'install requirements' on the notice that pops up.  Once the libraries are installed, you're good to go.


### Using commandline in git bash

As an alternative setup - this is more manual
1. Get the source code with `git clone https://github.com/QBI-Software/OPEXUploader.git` into a project directory.
2. Set up virtual environment with `virtualenv myenv --python=/<pathtopython>/python2.7` 
3. Activate it with (see online documentation for virtualenv for all options)
   3. [Windows] `cd myenv; Scripts\activate.bat` 
   3. [MacOSX] `cd myenv; ./bin/activate`
4. Load the required libraries from the requirements.txt file with `pip install -r requirements.txt`

## Running the App
The application consists of individual modules integrated with a main application which has a GUI (*uploader_app.py*).  

### From PyCharm
1. The full GUI application can be launched as follows: In the side menu, find the file called *uploader_app.py*, right-click or menu -> Run uploader_app.py.  
1. This will now appear in a dropdown configuration on top right, to which you can add individual modules in the same way.
1. To develop or debug a module, if the line `if "__name__" == "__main__"` is present at the bottom, the code can be run individually as described.  Argument inputs can be input as commandline arguments in the dropdown 'Edit Configurations' or edit the defaults in the parser.args section.

### From commandline (system dependent but the following is for linux)
You will most likely have to add the local project to the PYTHONPATH env - this can be added to your `bash.rc`
An example of running just the uploader (no GUI) is given below:
```
cd OPEXUploader
export PYTHONPATH=${PYTHONPATH}:.
python opexuploader/uploader.py --h
```

## Adding New Fields
The OPEX Uploader app has data parsers for each experiment type.  These map data from the raw data Excel sheets to the fields in the XNAT database.

See Fields_README for a comprehensive step by step implementation of adding or updating fields in OPEX Uploader.
https://github.com/QBI-Software/OPEXUploader/blob/master/resources/fields/Fields_README.md

1. See instructions for XNAT_Modules->opex_plugins for adding new fields to XNAT

1. The `expts` table in the `opexconfig.db` contains which data types are in XNAT.  The table fields here are also used for the report module so:
```
   + expt    : type of experiment (primary key)
   + xsitype : XNAT schema name
   + prefix  : Code to use as prefix with experiment IDs
   + name    : name of experiment (shown in dropdown list)
   + option  : argument for uploader.py (from dropdown list)
   + hasdates: used for the Visit module (if the visit date is not provided with the data, it can be added later from visits spreadsheet)
   + intervals: used for report (missing experiments)
   + total   : used  for report (missing experiments)
```

## Add a new module
Adding a new experiment module is a two step process. 
1. The XNAT database needs to create a table with the required fields [See instructions for XNAT_Modules->opex_plugins].
1. The OPEX Uploader application needs to extract the raw data and compose it appropriately for upload to XNAT.

## Data Parsers in OPEX Uploader
For each Data Type, create or, if possible reuse, a Data parser from the `dataparser` library.  It should inherit the **abstract Data Parser** so it is not necessary to provide the following functionality in the new parser:

1. Load data from CSV OR
1. Load data from Excel, specifying rows to skip, header row, sheet/tab number to use (passed in by args)
1. Class Properties: Loads data from the `opexconfig.db` for this Data type
    - info: xsd name (eg opex:acer) and prefix (eg 'ac')
    - fields: XNAT field names
1. Class Methods:
    - sortSubjects: extracts Subject IDs from data, checks if present in XNAT or needs to be mapped by incorrect IDs then groups all data rows per subject
    - formatDobNumber and formatCondensedDate: formats Excel dates

Each Parser must implement 3 functions (a good example of a minimal parser is AcerParser):
```
   init
   getSampleid
   mapData
```

1. Sample ID is the experiment ID in XNAT.  This is usually derived from *prefix_participantID_interval* .
1. Test and debug the Parser module directly to ensure the output is correct.  The `mapData()` shows how the data will be presented to XNAT for upload.
1. Tests should be created in the tests directory for each Data Parser.

## Script structure

1. `<Data>Parser.py`: parses one data file at a time and maps the data into the corresponding XNAT fields for upload
1. `uploader.py` is the main backend application (without the GUI) which can be run from the commandline
    - the method sequence:
        1. `__main__`:  parsers commandline args, connects to XNAT (or skip if DEBUG=1), runs core function (runDataUpload)
        2. `runDataUpload`: detects datatype, reads files in directory, creates DataParser for the datatype and runs uploadData for each file
        3. `uploadData`:  for each subject, creates a unique sample id, formats each row of data into XNAT fields as mandata (mandatory XNAT data) and motdata (XNAT fields) , runs upload to XNAT (`loadSampledata`) if not in test mode (`--checks`)
        4. `loadSampledata` : creates a pyxnat Experiment object, checks SampleID does not exist (unless overwrite option is set), sets creation date and checks other date formats, then creates an Experiment in XNAT 

An example of the commandline usage is (ie --checks prevents actual uploading to XNAT):
```
python uploader.py --expt fmri --exptdata "..\data\fmri" --checks
```

## GUI code
2. `uploader_app.py`: GUI version with wxPython
    - templates are in `gui` folder
    - use wxFormBuilder to modify templates
1. Commands (Buttons, Menus)
    - **RUN** calls `uploader.py` with appropriate args 
    - **HELP** for displaying README.md
    -  **MRI Scans organizer** - preparation step for MRI scans before uploading
    -  **REPORT** - generates data report from XNAT showing missing data
    -  **INCORRECT IDs** - storage of Incorrect Subject ID mappings for uploader
    -  **DATABASE** - configure database credentials for connection to XNAT 
    -  **DOWNLOAD CSVs** - pulls down table data from XNAT for all DataTypes to specified directory (option to include deltas between interval data)

## Compiling to distributable

A distributable release allows users to install the application directly on either Windows or MacOSX.
A setup.py script has been written to include all the required libraries.  If you use complex Python libraries, you may need to specify them here.
1. Update the version number in `uploader.py`

### Windows x64

1. Open the `setup.py` (also copied as `setup_win.py`)
1. Requirements specific for windows are provided in *requirements_win.txt* (run with `pip install -r requirements_win.txt`)

#### Build

In PyCharm Pro, from **Tools->Run setup.py->Task** , select *build* (and OK)
1. Any errors will show and need to be dealt with, if not it will say 'Done!'
1. Test the binary by opening the `build/exe_xxx/uploader.exe` (in File Manager)
1. On repeat runs, delete the *build* directory first.

#### Distributable

In PyCharm Pro, from **Tools->Run setup.py->Task** , select *bdist_msi* (and OK)
1. Test the installation by opening the `dist` directory (in File Manager) - it should install to your computer, then try running from the shortcut.
1. In some cases, the working directory is not added to the shortcut (it is configured to) and when the app is run, it gives some error message about not finding stuff.  Open the desktop shortcut Properties and in the `Start in` field, add the location of the installation (eg  "D:\Programs\QBI OPEX XNAT Uploader\")
1. Upload the msi file to Releases on Github
1. On repeat runs, delete the *dist* directory first.

### MacOSX
Unfortunately, incompatibilities with virtualenv and Frameworks on Macs mean that virtual environments cannot be used.  Also some library versions must be rolled back.  You may have to use MacPorts to get Python and its libraries installed properly - time for Google searching if you have problems!
1. Requirements specific for Mac are provided in *requirements_mac.txt* (run with `pip install -r requirements_mac.txt`)
1. In Pycharm Pro, run a terminal session.  
1. In the setup_mac.py script, you will see some instructions for running.  CutnPaste these:
```
# clear cache
rm -rf build dist __pycache__ .eggs
# build and distribute (use option -A for testing first although this can be misleading)
/Library/Frameworks/Python.framework/Versions/2.7/bin/python2.7 setup_mac.py py2app --matplotlib-backends='-'
# test the distributable
./dist/opexuploader.app/Contents/MacOS/opexuploader
```

The final step is to create a DMG from the opexuploader.app.  There are several ways to do this but one is to use Disk Utility.
1. Create an empty image with 500MB
1. name it with the version number (eg OPEXUploader_v1.1.1)
1. copy in the `opexuploader.app` (rename it first by right-click Info and type the new name "QBI OPEX Uploader App")
1. then upload the dmg to github (Releases).

*Quick reminder: Don't check the build and dist directory (or .eggs) into Github!!*