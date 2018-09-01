

## Install R Packages
### Install from Console
This is the most commonly used method to install R packages. In the following, we will install the `swirl` package and use it as an example to illustrate the process. In R console, simply type 
```
install.packages("swirl")
```
Note, the input **must** be a string. One argument that is oftentimes added is `dependencies=TRUE` as in 
```
install.packages("swirl", dependencies=TRUE)
```
By default, `dependencies=NA` which means `c("Depends", "Imports", "LinkingTo")`. Setting `dependencies=TRUE` adds `"Suggests"` to the previous list, which tells R to install all the packages needed to run a package, their examples, tests and vignettes.



### Install from Source Code
Occasionally, you might encounter an error message telling you that the package to be installed requires an R version greater than the one you currently have. You can, of course, choose to re-install R, which might necessitate re-installing all the other packages that are previously installed. What a hassle! Alternatively, you can choose to download the source code for the package and install from the source code directly.

1. In baidu.com, type `CRAN package swirl`. This should lead you to the swirl package hosted on CRAN.
2. Under `Downloads`, find `Package source` and download the file ending with `tar.gz`. Save it under a directory where you can easily find it.
3. In R console, type the following
```
install.packages("path_to_file/swirl_2.4.3.tar.gz", repos = NULL, type="source")
```
4. If the following information appears in the system

```
    ERROR: dependency 'lpSolve' is not available for package 'irr'
* removing 'D:/Rstudio/R-3.4.3/library/irr'
In R CMD INSTALL
Warning in install.packages :
  running command '"D:/Rstudio/R-3.4.3/bin/x64/R" CMD INSTALL -l "D:\Rstudio\R-3.4.3\library" "irr_0.84.tar.gz"' had status 1
Warning in install.packages :
  installation of package ‘irr_0.84.tar.gz’ had non-zero exit status
```

In R console, type the following
```
install.packages("lpSolve")
```



## Commonly Encountered Problems
### Warning in install.packages
This type of error messages have the following pattern.
```
Warning in install.packages :
  error message
```

The specific `error message` you might encounter can be very different from time to time. Some examples are as follows. 
```
Warning in install.packages :
  InternetOpenUrl failed: ''

Warning in install.packages :
  package ‘packagename’ is not available (for R version 3.5.0)

Warning in install.packages :
  unable to access index for repository https://cran.rstudio.com/src/contrib:
  cannot open URL 'https://cran.rstudio.com/src/contrib/PACKAGES'
Installing package into ‘C:/Users/YourUserName/Documents/R/win-library/3.5’
(as ‘lib’ is unspecified)

Warning in install.packages :
  unable to access index for repository https://cran.rstudio.com/src/contrib:
  cannot open URL 'https://cran.rstudio.com/src/contrib/PACKAGES'
```

#### Problems
In your R console, type `getOption("repos")` and see if you would get the following response. 
```
CRAN 
"https://cran.rstudio.com/" 
attr(,"RStudio")
[1] TRUE
```
If this is the case, then we've found the problem. When we install **R** and **R packages**, we are installing them from a `mirror` (镜像). If this mirror is located outside China, we might have trouble fetching data into R. The solution is to use a local mirror hosted in China. 

#### Solutions
1. In RStudio, `Tools -> Global Options -> Packages`
2. Under `CRAN mirror`, click `Change...`
3. Scroll down the list of CRAN mirrors and select the one mirror in China that is closest to you.
4. Click `OK` to confirm the changes. You're done! Try to install the package(s) again. 
