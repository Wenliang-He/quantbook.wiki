
## File Name
File names should be meaningful and end in .R.

**Good：**
`fit-models.R`
`utility-functions.R`

**Bad：**
`foo.r`
`stuff.r`

If files need to be run in sequence, prefix them with numbers:

`0-download.R`
`1-parse.R`
`2-explore.R`

### Summary
+ `DO`: Can use "-" or "_" to match.
+ `DO`: Be more specific.
+ `DONOT`: If files need to be run in sequence, prefix them with numbers


## Object names
Variable and function names should be lowercase. Use an underscore (_) to separate words within a name. Generally, variable names should be nouns and function names should be verbs. Strive for names that are concise and meaningful (this is not easy!).

**Good:** 
`day_one`
`day_1` 

**Bad:** 
`first_day_of_the_month`
`DayOne`
`dayone`
`djm1`

Where possible, avoid using names of existing functions and variables. Doing so will cause confusion for the readers of your code.

**Bad:** 
`T <- FALSE`
`c <- 10`
`mean <- function(x) sum(x)`

### Summary
 - `DO`: Variable and function names should be lowercase.
 - `DO`: Use an underscore (_) to separate words within a name.
 - `DO`: Generally, variable names should be nouns and function names should be verbs. 
 - `DO`: Strive for names that are concise and meaningful (this is not easy!).
 - `DONOT`: Avoid using names of existing functions and variables. 

## Line Length
The **maximum** line length is 80 characters.



## References
  - [Tutorial - Google](https://google.github.io/styleguide/Rguide.xml)
  - [Tutorial - Wickham](http://adv-r.had.co.nz/Style.html)
  - [Book - Advanced R - Wickham - 1Ed](http://adv-r.had.co.nz/)
  - [Book - Advanced R - Wickham - 2Ed](https://adv-r.hadley.nz/)
  - [Book - The tidyverse Style Guide](http://style.tidyverse.org/)
  - **The styler Package**
    - [Documentation - styler - R Package](http://styler.r-lib.org/)
    - [Source Code - GitHub](https://github.com/r-lib/styler)


