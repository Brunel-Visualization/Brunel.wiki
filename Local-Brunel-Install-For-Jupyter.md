We are working on improving local installs, but if you would like to try Brunel from your local Jupyter installation, here is one way to do this (Note, this has not been tried on Jupyter 4.x):

Note: Java (7 or higher) must also be installed on the machine.

1.  Download and unzip [Apache TomEE with JAX-RS](http://tomee.apache.org/downloads.html)
2.  Download and unzip both the Brunel source code and the Brunel distribution (brunel-all) from the [latest release](https://github.com/Brunel-Visualization/Brunel/releases)
3.  Find the brunel `.war` file located in the `/java` subdirectory within `brunel-all`
4.  Rename this file to `BrunelServices.war`
5.  Copy `BrunelServices.war` to the `webapps` sub-directory inside of TomEE
6.  Start TomEE by running `startup` located in the `/bin` directory within TomEE
7.  Within the brunel source code, navigate to the `python` directory
8.  Use: `pip install .`  (don't forget the '.')
9.  Start IPython 

You should now be able to use Brunel from an IPython notebook using Python 3.

```
import pandas as pd
import brunel as brunel

[...make a pandas DataFrame...]

%brunel [...brunel syntax...]

```

###R Notebooks

To use R notebooks, first follow the steps above, then set the following environment variable on your system before starting IPython:

```
BRUNEL_SERVER = http://localhost:8080/BrunelServices
```

Then, follow the Brunel [Setup for Usage instructions for R](https://github.com/Brunel-Visualization/Brunel/tree/master/R).