Before creating a new release of the JDBC Driver (https://github.com/cvitter/Riak-TS-JDBC-Driver/releases) you need to update the following files:

**pom.xml**:
* Increment the ```<version>0.5</version>``` tag to the correct value for the new release.

**Driver.java**:
* Update the following variables to the correct value for the new release:
```
private static int MAJOR_VERSION = 0;
private static int MINOR_VERSION = 5;
```

**DatabaseMetaData.java**:
* Update the following variables to the correct value for the new release:
```
private static String DRIVER_VERSION = "0.5";
private static int DRIVER_MAJOR_VERSION = 0;
private static int DRIVER_MINOR_VERSION = 5;
```
* If the driver release is related to the release of an updated version of Riak TS you should also update the following variable to reflect the latest version of Riak TS that the driver supports:
```
private static String DATABASE_PRODUCT_VERSION = "1.3";
```