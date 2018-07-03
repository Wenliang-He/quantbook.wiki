
`install.packages("swirl")`


----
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
