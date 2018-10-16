## python

At the moment pysiral only supports python 2.7, a version for python 3 is planned for the near future. Users should therefore install a python 2.7 64bit distribution as the first step. The 32bit version of python is insufficient for the memory requirements of the radar altimeter processing chain. 

The requirements for pysiral are

- python 2.7 64bit distribution
- setuptools (version >= 18.0.0)
- cython
- numpy 

### python environments

It is recommended to use pysiral in defined virtual environments, especially in an operational setup. This step is optional however. 

Creating a python environment with the name `ENV_NAME` (e.g. `pysiral-production`) with the Anaconda distribution:

```
# Create the environment
> conda create --name ENV_NAME -y python=2.7 cython numpy
 
# Activate environment
> activate ENV_NAME
 
# (Optional: update pip)
> python -m pip install --upgrade pip
```

Creating a python environment with the `virtualenv` python package:

```
> virtualenv ENV_NAME
> source ENV_NAME/bin/activate

# Make sure setuptools are of version 18 or older
> pip install setuptools>=18.0

# Install numpy & cython
> pip install numpy cython
```

## Installing pysiral

The pysiral python package can be installed using `pip`. This process will also install all python packages required for pysiral. The commands to install pysiral are: 

1. (optional) Activate the python environment

   `activate ENV_NAME`
2. Install pysiral directly from github. The user needs to specify the version `X.Y.Z` (e.g. `0.6.4`). 

   `pip install https://github.com/shendric/pysiral/archive/vX.Y.Z.tar.gz`


***

⚠️ Windows Users: 

pysiral depends on pykdtree via pyresample. The build process of pykdtree of the current version will fail with the Visual C++ for Python 2.7 compiler due to a missing library. To solve this issue, copy [stdint.h](https://github.com/mattn/gntp-send/blob/master/include/msinttypes/stdint.h) into the include directory of the compiler:

`%APPDATA%\Local\Programs\Common\Microsoft\Visual C++ for Python\9.0\VC\include`

## Location of scripts and config files

After the installation of the python package, scripts and config files can be found at the following location. 

- **python package**: `PATH_OF_PYTHON_DIST_OR_ENV/Lib/site-packages/pysiral`
- **config files**: `USER_HOME/.pysiral-cfg` (ℹ️ The path in the user home directory after a fresh installation will only be created at the first import of pysiral in python)


