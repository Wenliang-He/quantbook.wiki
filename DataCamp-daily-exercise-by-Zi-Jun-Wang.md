2018/7/5

**1.What is the result of the following code?**
```
c(3, 1, 2, 1) * c(1, 2, 1, 1)

·[1] NA
·An error
·[1] 12
·[1] 3 2 2 1

KEY:[1]3 2 2 1
```

**2.Which of the following is a categorical variable?**
```
·Weight
·Temperature
·Volume
·Weekday

KEY:Weekday
```

**3.Following is a preview of the matrices mat_1 and mat_2:**
```
 mat_1
     [,1] [,2]
[1,]    4    4
[2,]    2    2

 mat_2
     [,1] [,2]
[1,]    2    2
[2,]    1    1

OUTPUT:
     [,1] [,2]
[1,]    8    8
[2,]    2    2

·mat_1 - mat_2
·mat_1 + mat_2
·mat_1 * mat_2

KEY：mat_1 * mat_2
```

**4.Select the script that produces the output shown.**
```
OUTPUT:
[1] "numeric"

·x <- c("b", "a")
class(x)
·x <- c(5, 1)
class(x)
·x <- c(FALSE, TRUE)
class(x)

KEY：
x <- c(5, 1)
class(x)
```

**5.Complete the script to produce the output shown.**
```
OUTPUT：
Dec May Jan Feb 
 80  12  31  90 

SCRIPT：
y <- c(80, 12, 31, 90)
q <- c("Dec", "May", "Jan", "Feb")
names(______) <- q
y

KEY:y
```

**6.Select the output produced by the script.**
```
CODE:
x <- c(10, 8, 14, 5, 2)
x == 8

·[1] FALSE  TRUE FALSE FALSE FALSE
·[1] FALSE FALSE FALSE  TRUE  TRUE
·[1] FALSE  TRUE FALSE  TRUE  TRUE

KEY：[1] FALSE  TRUE FALSE FALSE FALSE
```

2018/7/6

**1.Complete the script to produce the output shown.**
```
OUTPUT:
[1]  8.2 -2.5

SCRIPT:
lst <- list(
    x = c(8.2, -2.5), 
    y = c(FALSE, FALSE), 
    z = c("s", "t")
)
lst______

·[[1]]
·[1]
·(1)
·["1"]

KEY:[[1]]
```
**2.Select the script that produces the output shown.**
```
OUTPUT:
[1] 9

·x <- 2
 y <- 1
 x * y 
·x <- 3
 y <- 2
 x ^ y 
·x <- 4
 y <- 1
 x ^ y 

KEY：
 x <- 3
 y <- 2
 x ^ y
```
**3.Select the output produced by the script.**
```
CODE：
y <- c(-15, 17, -11, -4, 9, -14)
y[1:2]

·[1] -11  -4
·[1] -15  17
·[1]  17 -11  -4   9

KEY：[1] -15  17
```
**4.Complete the script to produce the output shown.**
```
OUTPUT:
Nov Oct Apr Sep 
 80  12  31  90 

SCRIPT:
z <- c(80, 12, 31, 90)
r <- c("Nov", "Oct", "Apr", "Sep")
______(z) <- r
z

KEY:names
```
**5.Complete the script to produce the output shown.**
```
OUTPUT:
  r   q   p 
 34  17 -11 

SCRIPT:
y <- c(34, 17, -11)
names(y) <- ______
y

KEY:c("r", "q", "p")
```
**6.What types of data structures can a list hold in R?Select the correct option.**
```
·Only vectors
·Only data frames
·Only matrices
·Vectors, matrices, data frames, and lists

KEY：Vectors, matrices, data frames, and lists
```