In this page we discuss the main sources of error in IsoriX and how to solve them.

The current errors you may currently encounter are the following:

### 1. Error about viridisLite

```R
Error in getExportedValue(pkg, name) :
  cannot open file '~/R/win-library/3.3/viridisLite/data/Rdata.rdb': No such file or directory
```

This error seems to appear when the package viridisLite is not installed on your system. We do not use this package, but for some reasons still unknown to us rasterVis (which we use) is trying to find the package on your system and complains if it does not find it. The fix is simple, albeit ugly, just install the package:

```R
install.packages("viridisLite")
```

we are thinking about a better solution!

### 2. Problem with the large elevation raster

There are several problems related to the download of the elevation raster. For example:

```R
Error in .rasterObjectFromFile(x, band = band, objecttype = "RasterLayer",  :
  Cannot create a RasterLayer object from this file. (file does not exist)
```

This is related to two issues, one of which we are responsible for (there is a bug in the GetElev() function in IsoriX 0.4-1). We have solved the bug and dealt with the other (Windows specific) issue in the new function getelev() in the development version. So the best for you is to remove the tiff file from your system if you are in troubles and to copy and paste the code of the file: [gelev.R](https://github.com/courtiol/IsoriX_project/blob/master/IsoriX/R/getelev.R). Then you can just use getelev() and you used to use GetElev():

```R
getelev()
```

That should work.


### Something else?

Feel free to write to us! To get our emails, just type in R:

```R
?IsoriX::IsoriX
```

and you will see our email at the end of the document.




