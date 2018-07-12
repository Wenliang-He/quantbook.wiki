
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
+ Can use "-" or "_" to match.
+ Be more specific.
- If files need to be run in sequence, prefix them with numbers

## Identifiers
Don't use underscores ( _ ) or hyphens ( - ) in identifiers. Identifiers should be named according to the following conventions. The preferred form for variable names is all lower case letters and words separated with dots (variable.name), but variableName is also accepted; function names have initial capital letters and no dots (FunctionName); constants are named like functions but with an initial k.

 - variable.name is preferred, variableName is accepted 

**Good:** 
`avg.clicks` 

**OK:** 
`avgClicks`

**Bad:** 
`avg_Clicks`

 - FunctionName 

**Good:** 
`CalculateAvgClicks`

**Bad:** 
`calculate_avg_clicks`, `calculateAvgClicks` 

Make function names verbs. 

**Exception:** 
When creating a classed object, the function name (constructor) and class should match (e.g., lm).

 - kConstantName

### Summary
 - Don't use underscores ( _ ) or hyphens ( - ) in identifiers.
 - Use lower case letters and words separated with dots (variable.name).
 - Function names have initial capital letters and no dots (FunctionName)
 - Constants are named like functions but with an initial k.
 - Generally, variable names should be nouns and function names should be verbs.(WH)
 - Strive for names that are concise and meaningful.(WH)
 - Avoid using names of existing functions and variables. (WH)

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


