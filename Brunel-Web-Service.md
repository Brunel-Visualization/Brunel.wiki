If needed, Brunel can run as a Web Service which exposes a REST API for creating visualizations.

Note: Java (7 or higher) must also be installed on the machine.

1.  Set the local environment variable `BRUNEL_SERVER` = `http://localhost:8080/BrunelServices`
1.  Download and unzip [Apache TomEE with JAX-RS](http://tomee.apache.org/downloads.html)
2.  Download and unzip both the Brunel source code and the Brunel distribution (brunel-all) from the [latest release](https://github.com/Brunel-Visualization/Brunel/releases)
3.  Find the brunel `.war` file located in the `/java` subdirectory within `brunel-all`
4.  Rename this file to `BrunelServices.war`
5.  Copy `BrunelServices.war` to the `webapps` sub-directory inside of TomEE
6.  Start TomEE by running `startup` located in the `/bin` directory within TomEE
