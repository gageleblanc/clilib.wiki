## Overview

wheel_utils is a command line utility that can help you easily parse information from a python project or build the project and pull all of its dependencies in, allowing it to be installed without an internet connection. This is valuable in enterprise applications.

The current functionality of wheel_utils is:
* Ability to print project requirements (as defined in setup.py) as json
* Ability to fetch project requirements
* Ability to build project
* Ability to build archive of project and requirements

## Usage

```usage: wheel_utils [-h] [-d] [-w WORKING_DIRECTORY] {build-archive,build-wheel,fetch-requirements,show-requirements} ...

Various utilities for inspecting python projects

optional arguments:
  -h, --help            show this help message and exit
  -d, --debug           Add additional debugging output
  -w WORKING_DIRECTORY, --working-directory WORKING_DIRECTORY
                        Directory of project to inspect. Default is the same directory this script is run from.

subcommands:
  Available Subcommands

  {build-archive,build-wheel,fetch-requirements,show-requirements}
    build-archive       Build archive of current project and it's requirements, installable locally without internet.
    build-wheel         Build wheel from setup.py in working directory
    fetch-requirements  Fetch install requirements to specified output directory.
    show-requirements   Return install requirements as json
```

### build-archive
```
usage: wheel_utils build-archive [-h] [-p PYTHON_EXECUTABLE] [-i PIP_EXECUTABLE] [-a ARCHIVE_TYPE] [-c COMPRESSION]

Build archive of current project and it's requirements, installable locally without internet.

optional arguments:
  -h, --help            show this help message and exit
  -p PYTHON_EXECUTABLE, --python-executable PYTHON_EXECUTABLE
                        Python executable to use for building wheel. Default is python3
  -i PIP_EXECUTABLE, --pip-executable PIP_EXECUTABLE
                        Path to pip executable. Default is pip3.
  -a ARCHIVE_TYPE, --archive-type ARCHIVE_TYPE
                        Type of archive to create. Default is zip, tar is also allowed.
  -c COMPRESSION, --compression COMPRESSION
                        Type of compression to use. Default is gz. This is only used for tar archive type.
```

### build-wheel

```
usage: wheel_utils build-wheel [-h] [-p PYTHON_EXECUTABLE]

Build wheel from setup.py in working directory

optional arguments:
  -h, --help            show this help message and exit
  -p PYTHON_EXECUTABLE, --python-executable PYTHON_EXECUTABLE
                        Python executable to use for building wheel. Default is python3
```

### fetch-requirements

```
usage: wheel_utils fetch-requirements [-h] [-o OUTPUT] [-p PIP_EXECUTABLE]

Fetch install requirements to specified output directory.

optional arguments:
  -h, --help            show this help message and exit
  -o OUTPUT, --output OUTPUT
                        Directory to output downloaded requirements to. Default is ./reqs
  -p PIP_EXECUTABLE, --pip-executable PIP_EXECUTABLE
                        Path to pip executable. Default is pip3.
```

### show-requirements

```
usage: wheel_utils show-requirements [-h]

Return install requirements as json

optional arguments:
  -h, --help  show this help message and exit
```
