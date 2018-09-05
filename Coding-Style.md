### SSCI - Coding Style

 - go through tidyverse Style Guide
 - go through students' R code
 - pick about 5 common types of mistakes
 - choose a good package to use
    - has separate functions to identify mistakes and format R code
    - usability

#### Non-invasive Source Code Formatting

[https://github.com/rstats-gsoc/gsoc2017/wiki/Noninvasive-source-code-formatting](https://github.com/rstats-gsoc/gsoc2017/wiki/Noninvasive-source-code-formatting)

[https://ai.google/research/pubs/pub44667](https://ai.google/research/pubs/pub44667)


#### Style Guides

[Google R Style Guide](https://google.github.io/styleguide/Rguide.xml)

[Advanced R Style Guide](http://adv-r.had.co.nz/Style.html)

[tidyverse Style Guide](http://style.tidyverse.org/)

#### Packages

[rfmt << Google R Style Guide](https://github.com/google/rfmt)

[lintr << Advanced R Style Guide](https://github.com/jimhester/lintr)

[styler << tidyverse Style Guide](http://styler.r-lib.org/)

#### formatR

[https://yihui.name/formatr/](https://yihui.name/formatr/)

[https://github.com/yihui/formatR](https://github.com/yihui/formatR)




## Notation and naming
## File Name
File names should be meaningful and end in .R.

**Good：**
```
fit-models.R
utility-functions.R
```
**Bad：**
```
foo.r
stuff.r
```

If files need to be run in sequence, prefix them with numbers:
```
0-download.R
1-parse.R
2-explore.R
```

### Summary
+ `DO`: Can use "-" or "_" to match.
+ `DO`: Be more specific.
+ `DONOT`: If files need to be run in sequence, prefix them with numbers


## Object names
Variable and function names should be lowercase. Use an underscore (_) to separate words within a name. Generally, variable names should be nouns and function names should be verbs. Strive for names that are concise and meaningful (this is not easy!).

**Good:** 
```
day_one
day_1
```
**Bad:** 
```
first_day_of_the_month
DayOne
dayone
djm1
```
Where possible, avoid using names of existing functions and variables. Doing so will cause confusion for the readers of your code.

**Bad:** 
```
T <- FALSE
c <- 10
mean <- function(x) sum(x)
```

### Summary
 - `DO`: Variable and function names should be lowercase.
 - `DO`: Use an underscore (_) to separate words within a name.
 - `DO`: Generally, variable names should be nouns and function names should be verbs. 
 - `DO`: Strive for names that are concise and meaningful (this is not easy!).
 - `DONOT`: Avoid using names of existing functions and variables. 

## Line Length
Strive to limit your code to 80 characters per line. This fits comfortably on a printed page with a reasonably sized font. If you find yourself running out of room, this is a good indication that you should encapsulate some of the work in a separate function.

### Summary
 - `DO`: The **maximum** line length is 80 characters.
 - `Do`:  If running out of room,to encapsulate some of the work in a separate function.


## Indentation
When indenting your code, use two spaces. Never use tabs or mix tabs and spaces.

The only exception is if a function definition runs over multiple lines. In that case, indent the second line to where the definition starts:
```
long_function_name <- function(a = "a long argument", 
                               b = "another argument",
                               c = "another long argument") {
        # As usual code is indented by two spaces.
}
```
### Summary
 - `DO`: When indenting your code, use two spaces.
 - `DONOT`: Never use tabs or mix tabs and spaces. 
 - `Exception`: When a line break occurs inside parentheses, align the wrapped line with the first character inside the parenthesis.
## Syntax
## Spacing
Place spaces around all infix operators (`=`,` +`, `-`, `<-`, etc.). The same rule applies when using = in function calls. Always put a space after a comma, and never before (just like in regular English).

**Good:** 
```
tab.prior <- table(df[df$days.from.opt < 0, "campaign.id"])
total <- sum(x[, 1])
total <- sum(x[1, ])
```
**Bad:** 
```
tab.prior <- table(df[df$days.from.opt<0, "campaign.id"])   # Needs spaces around '<'
tab.prior <- table(df[df$days.from.opt < 0,"campaign.id"])  # Needs a space after the comma
tab.prior<- table(df[df$days.from.opt < 0, "campaign.id"])  # Needs a space before <-
tab.prior<-table(df[df$days.from.opt < 0, "campaign.id"])   # Needs spaces around <-
total <- sum(x[,1])                                         # Needs a space after the comma
total <- sum(x[ ,1])                                        # Needs a space after the comma, not before
```
There’s a small exception to this rule: `:`, `::` and `::: don’t need spaces around them.

**Good:** 
```
x <- 1:10
base::get
```
**Bad:** 
```
x <- 1 : 10
base :: get
```

Place a space before left parentheses, except in a function call.

**Good:** 
```
if (debug) do(x) 
plot(x, y)
```

**Bad:** 
```
if(debug)do(x)
plot (x, y)
```

Extra spacing (i.e., more than one space in a row) is ok if it improves alignment of equal signs or assignments (`<-`).
```
list(
  total = a + b + c, 
  mean  = (a + b + c) / n
)
```
Do not place spaces around code in parentheses or square brackets (unless there’s a comma, in which case see above).

**Good:**
```
if (debug) do(x)
diamonds[5, ]
```
**Bad:**
```
if ( debug ) do(x)     # No spaces around debug
x[1,]                  # Needs a space after the comma
x[1 ,]                 # Space goes after comma not before
``` 
### Summary
 - `DO`: Place spaces around all infix operators (`=`, `+`, `-`, `<-`, etc.).
 - `DO`: The same rule applies when using `= `in function calls. 
 - `DO`: Always put a space after a comma, and never before (just like in regular English).
 - `DONOT`: `:`, `::` and `:::` don’t need spaces around them.
 - `DO`: Place a space before left parentheses, except in a function call.
 - `DO`: Extra spacing (i.e., more than one space in a row) is ok if it improves alignment of equal signs or assignments (`<-`).
 - `DONOT`: Do not place spaces around code in parentheses or square brackets (unless there’s a comma, in which case see above).

## Curly Braces
An opening curly brace should never go on its own line and should always be followed by a new line. A closing curly brace should always go on its own line, unless it’s followed by `else`.

Always indent the code inside curly braces.

**Good:**
```
if (y < 0 && debug) {
  message("Y is negative")
}

if (y == 0) {
  log(x)
} else {
  y ^ x
}
```
**Bad:**
```
if (y < 0 && debug)
message("Y is negative")

if (y == 0) {
  log(x)
} 
else {
  y ^ x
}
```

It’s ok to leave very short statements on the same line:
```
if (y < 0 && debug) message("Y is negative")
```
### Summary
 - `DONOT`: An opening curly brace should never go on its own line and should always be followed by a new line.
 - `DO`: A closing curly brace should always go on its own line, unless it’s followed by else.
 - `DO`: Always indent the code inside curly braces.
 - `DO`: It’s ok to leave very short statements on the same line.

## Assignment
Use `<-`, not `=`, for assignment.

**Good:**
```
x <- 5
```
**Bad:**
```
x = 5
```
### Summary
 - `DO`: Use `<-`.
 - `DONOT`: Not use `=`.

## Semicolons
 - `DONOT`: Do not terminate your lines with semicolons or use semicolons to put more than one command on the same line. (Semicolons are not necessary)

## Organization
## General Layout and Ordering
 - `DO`: Use the same general ordering:
   - 1.Copyright statement comment
   - 2.Author comment
   - 3.File description comment, including purpose of program, inputs, and outputs
   - 4.`source()` and `library()` statements
   - 5.Function definitions
   - 6.Executed statements, if applicable (e.g., print, plot)
 - `DO`: Unit tests should go in a separate file named `originalfilename_test.R`.

## Commenting Guidelines
Comment your code. Each line of a comment should begin with the comment symbol and a single space: #. Comments should explain the why, not the what.
```
# Create histogram of frequency of campaigns by pct budget spent.
hist(df$pct.spent,
     breaks = "scott",  # method for choosing number of buckets
     main   = "Histogram: fraction budget spent by campaignid",
     xlab   = "Fraction of budget spent",
     ylab   = "Frequency (count of campaignids)")
```
Use commented lines of - and = to break up your file into easily readable chunks.
```
# Load data ---------------------------

# Plot data ---------------------------
```
### Summary
 - `DO`: Each line of a comment should begin with the comment symbol and a single space: `#`.
 - `DO`: Comments should explain the why, not the what.
 - `DO`: Use commented lines of `-` and `=` to break up your file into easily readable chunks.

## Function Definitions and Calls
Function definitions should first list arguments without default values, followed by those with default values.

In both function definitions and function calls, multiple arguments per line are allowed; line breaks are only allowed between assignments. 

**Good:**
```
PredictCTR <- function(query, property, num.days,
                       show.plot = TRUE)
```
**Bad:**
```
PredictCTR <- function(query, property, num.days, show.plot =
                       TRUE)
```
Ideally, unit tests should serve as sample function calls (for shared library routines).

### Summary
 - `DO`: Function definitions should first list arguments without default values, followed by those with default values.
 - `DO`: In both function definitions and function calls, multiple arguments per line are allowed.
 - `DONOT`: Do not allowed line breaks except between assignments. 
 - `DO`: Unit tests should serve as sample function calls (for shared library routines).

## Function Documentation
 - `DO`: Functions should contain a comments section immediately below the function definition line.
 - `DO`: Comments should consist of a one-sentence description of the function.
 - `DO`: A list of the function's arguments, denoted by `Args:`, with a description of each (including the data type).
 - `DO`: A description of the return value, denoted by `Returns:`. 
 - `DO`: The comments should be descriptive enough that a caller can use the function without reading any of the function's code.

## Example Function
```
CalculateSampleCovariance <- function(x, y, verbose = TRUE) {
  # Computes the sample covariance between two vectors.
  #
  # Args:
  #   x: One of two vectors whose sample covariance is to be calculated.
  #   y: The other vector. x and y must have the same length, greater than one,
  #      with no missing values.
  #   verbose: If TRUE, prints sample covariance; if not, not. Default is TRUE.
  #
  # Returns:
  #   The sample covariance between x and y.
  n <- length(x)
  # Error handling
  if (n <= 1 || n != length(y)) {
    stop("Arguments x and y have different lengths: ",
         length(x), " and ", length(y), ".")
  }
  if (TRUE %in% is.na(x) || TRUE %in% is.na(y)) {
    stop(" Arguments x and y must not have missing values.")
  }
  covariance <- var(x, y)
  if (verbose)
    cat("Covariance = ", round(covariance, 4), ".\n", sep = "")
  return(covariance)
}
```
## TODO Style
Use a consistent style for TODOs throughout your code. 
```
TODO(username): Explicit description of action to be taken
```

## References
  - [Tutorial - Google](https://google.github.io/styleguide/Rguide.xml)
  - [Tutorial - Wickham](http://adv-r.had.co.nz/Style.html)
  - [Book - Advanced R - Wickham - 1Ed](http://adv-r.had.co.nz/)
  - [Book - Advanced R - Wickham - 2Ed](https://adv-r.hadley.nz/)
  - [Book - The tidyverse Style Guide](http://style.tidyverse.org/)
  - **The styler Package**
    - [Documentation - styler - R Package](http://styler.r-lib.org/)
    - [Source Code - GitHub](https://github.com/r-lib/styler)


