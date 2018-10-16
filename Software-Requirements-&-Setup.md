## python

At the moment pysiral only supports python 2.7, a version for python 3 is planned for the near future. Users should therefore install a python 2.7 64bit distribution as the first step. The 32bit version of python is insufficient for the memory requirements of the radar altimeter processing chain. 

The requirements for pysiral are

- python 2.7 64bit distribution
- setuptools (version >= 18.0.0)
- cython
- numpy 

### python environments

It is recommended to use pysiral in defined virtual environments, especially in an operational setup. This step is optional however. 

Creating a python environment with the Anaconda distribution:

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

