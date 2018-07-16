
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
An opening curly brace should never go on its own line; a closing curly brace should always go on its own line. You may omit curly braces when a block consists of a single statement; however, you must consistently either use or not use curly braces for single statement blocks.
```
if (is.null(ylim)) {
  ylim <- c(0, 0.06)
}
```
xor (but not both)
```
if (is.null(ylim))
  ylim <- c(0, 0.06)
```
Always begin the body of a block on a new line.
BAD: 
if (is.null(ylim)) ylim <- c(0, 0.06) 
if (is.null(ylim)) {ylim <- c(0, 0.06)}








## References
  - [Tutorial - Google](https://google.github.io/styleguide/Rguide.xml)
  - [Tutorial - Wickham](http://adv-r.had.co.nz/Style.html)
  - [Book - Advanced R - Wickham - 1Ed](http://adv-r.had.co.nz/)
  - [Book - Advanced R - Wickham - 2Ed](https://adv-r.hadley.nz/)
  - [Book - The tidyverse Style Guide](http://style.tidyverse.org/)
  - **The styler Package**
    - [Documentation - styler - R Package](http://styler.r-lib.org/)
    - [Source Code - GitHub](https://github.com/r-lib/styler)


