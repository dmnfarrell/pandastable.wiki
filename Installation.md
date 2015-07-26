On all operating systems installations of Python should include the pip tool. This means a simple call as follows should install all dependencies:

    pip3 install pandastable

However this might not work well because matplotlib has library dependencies that users might find confusing. Advice for each OS is given below:

## Linux
For is usually easier to first install matplotlib and numpy using the package manager. For example in Ubuntu/Debian based distributions you can issue the command:

    sudo apt-get install python3-matplotlib python3-numpy python3-pandas 

This assumes you are still using Python-2.x as the default python install so version 3 must be specified. Then run the pip command above. Note that on some distros if the repository pandas version is too old pip will install a newer version.

## Windows

It is much easier to install matplotlib in windows using the binary installer rather than using pip. You can download this [here](http://matplotlib.org/downloads.html). Pick the appropriate version for your system but use the python 3.4 file e.g. 'matplotlib-1.4.3.win32-py3.4.exe'

pandas should install ok with the pip installer. In windows pip.exe is located under C:\Python34\Scripts.

Note that there is an [MSI installer](http://dmnfarrell.github.io/pandastable/) for the DataExplore application if that's all you need.

Note that the Python pydata stack can also be installed at once using [miniconda](http://conda.pydata.org/miniconda.html). This includes a version of Python itself.

## Mac OSX (not tested yet)

If using macports:

   sudo port install py34-pip
   sudo pip-3.4 install matplotlib numpy pandas

For using homebrew see [here](http://penandpants.com/2012/02/24/install-python/).

##Using the source distribution file

You can download the latest tar.gz file [here](https://github.com/dmnfarrell/pandastable/releases/latest/) and do the following:

```
tar -xzvf pandastable.version.tar.gz
cd pandastable
sudo python3 setup.py install 
```

Note that you still need to have installed the dependencies as above.
