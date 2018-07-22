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
2018/7/7

**1.Complete the script to produce the output shown.**
```
OUTPUT:
[1] -8 -4  2

SCRIPT:
z <- ______(-8, -4, 2)
z

KEY:c
```
**2.Select the script that produces the output shown.**
```
Following is a preview of the matrix x:
     [,1] [,2] [,3] [,4]
[1,]    1    5    9   13
[2,]    2    6   10   14
[3,]    3    7   11   15
[4,]    4    8   12   16

OUTPUT:
[1] 9

·x[4, 2]
·x[1, 3]
·x[, 1]

KEY:x[1, 3]
```
**3.Select the script that produces the output shown.**
```
Following is a preview of the matrix mat:
     [,1] [,2] [,3] [,4]
[1,]   21   25   29   33
[2,]   22   26   30   34
[3,]   23   27   31   35
[4,]   24   28   32   36

OUTPUT:
     [,1] [,2]
[1,]   22   30
[2,]   24   32

·mat[1:3, c(2, 4)]
·mat[c(1, 2), c(2, 4)]
·mat[c(2, 4), c(1, 3)]

KEY:mat[c(2, 4), c(1, 3)]
```
**4.Select the output produced by the script.**
```
CODE：
fri <- c(9, 36, 2, 29, 44, 33)
fri[6]

·[1] 2
·[1] 36
·[1] 33

KEY:[1] 33
```
**5.What is the output of the following code?Select the correct option.**
```
x <- c(15, 10, 12)
order(x)

·[1] 2 1 3
·[1] 15 12 10
·[1] 10 12 15
·[1] 2 3 1

KEY:[1] 2 3 1
```
**6.Which of the following is a categorical variable?Select the correct option.**
```
·Height
·Area
·Distance
·Continent

KEY:Continent
```
2018/7/8

**1.Complete the script to produce the output shown.**
```
OUTPUT:
  p q
x 5 6
y 7 8

SCRIPT:
matrix(
    5:8, nrow = 2, byrow = TRUE,
    dimnames = list(______, c("p", "q"))
)

KEY:c("x", "y")
```
**2.Complete the script to produce the output shown.**
```
OUTPUT:
[1] happy   happy   unhappy
Levels: unhappy < happy

SCRIPT:
mood <- c("happy", "happy", "unhappy")
factor(______, levels = c("unhappy", "happy"), ordered = TRUE)

KEY:mood
```
**3.Complete the script to produce the output shown.**
```
OUTPUT:
   q  r
x 13 14
y 15 16

SCRIPT:
matrix(
    13:16, nrow = 2, byrow = TRUE,
    dimnames = ______(c("x", "y"), c("q", "r"))
)

KEY:list
```
**4.Complete the script to produce the output shown.**
```
OUTPUT:
     [,1] [,2]
[1,]    2    5
[2,]    1    8
[3,]    3    6

SCRIPT:
cbind(______, c(5, 8, 6))

KEY:c(2,1,3)
```
**5.Complete the script to produce the output shown.**
```
OUTPUT:
[1] 12

SCRIPT:
x <- c(6, 5, 1)
# Add all the elements in x
_____(x)

KEY:sum
```
**6.Select the output produced by the script.**
```
CODE:
x <- c(28, 13, 37)

·[1] 3 1 2
·[1] 13 28 37
·[1] 2 1 3

KEY:[1] 2 1 3
```
**7.Complete the script to produce the output shown.**
```
OUTPUT:
[1] 1

SCRIPT:
x <- c(1, 1, 1)
# Find the average of x
mean____

KEY:(x)
```
2018/7/9

**1.Complete the script to produce the output shown.**
```
OUTPUT:
[1] 47 18

SCRIPT:
p <- c(47, 24, 18, 33, 31, 15)
p[_____]

KEY:c(1, 3)
```
**2.Select the output produced by the script.**
```
Following is a preview of the dataframe df:
  x   y    z
1 H May 2010
2 N Oct 2015
3 T Mar 2018
4 W Aug 2017
5 V Feb 2019

CODE:
df[1:3, "z"]

·[1] 2010 2015 2018
·[1] 2010
·[1] 2015 2018 2019

KEY:[1] 2010 2015 2018
```
**3.Complete the script to produce the output shown.**
```
Following is a preview of the dataframe df:
   x y  z
1 47 A 34
2 13 B 50
3  5 C 22
4 46 D 42

OUTPUT:
   x y  z
3  5 C 22
1 47 A 34
4 46 D 42
2 13 B 50

SCRIPT:
idx <- order(df$z, decreasing = ______) 
df[idx, ]

KEY:FALSE
```
**4.Complete the script to produce the output shown.**
```
OUTPUT:
     [,1] [,2]
[1,]    3    5
[2,]    4    8
[3,]    2    6

SCRIPT:
(c(3, 4, 2), c(5, 8, 6))

KEY:cbind
```
**5.Select the script that produces the output shown.**
```
Following is a preview of the matrix x:
     [,1] [,2] [,3] [,4]
[1,]    1    5    9   13
[2,]    2    6   10   14
[3,]    3    7   11   15
[4,]    4    8   12   16

OUTPUT:
[1]  4  8 12 16

·x[, 4]
·x[4, ]
·x[2, 4]

KEY:x[4, ]
```
**6.Complete the script to produce the output shown.**
```
OUTPUT：
     [,1] [,2]
[1,]    1    6
[2,]    2    7
[3,]    4    8

SCRIPT：
cbind(c(1, 2, 4), （6,7,8）)
cbind(c(1, 2, 4),_________ )

KEY:c(6, 7, 8)
```
2018/7/10

**1.Select the script that produces the output shown.**
```
Following is a preview of the matrix x:
     [,1] [,2]
[1,]    2    4
[2,]    4    8
[3,]    8    4

OUTPUT：
     [,1] [,2]
[1,]    1    3
[2,]    3    7
[3,]    7    3

·x - 1
·x + 1
·x + 4

KEY:x - 1
```

**2.Complete the script to produce the output shown.**
```
OUTPUT：
[1] 20 12

SCRIPT：
store <- list(prod = c("A", "B"), cost = c(20, 12))
store_____

KEY:$cost
```
**3.Complete the script to produce the output shown.**
```
Following is a preview of the dataframe products:
  item cost profit sold_out
1    A   50     15    FALSE
2    B   46      5     TRUE
3    B   28     10    FALSE
4    A   38     12    FALSE
5    B   20      5     TRUE

OUTPUT:
  item cost profit sold_out
2    B   46      5     TRUE
5    B   20      5     TRUE

SCRIPT:
subset(_____, sold_out)

KEY:products
```
**4.Which of the following is the recommended method of assigning a value to a variable?Select the correct option.**
```
·z -> 3
·z gets 3
·z == 3
·z <- 3

KEY:z <- 3
```
**5.Select the script that produces the output shown.**
```
Following is a preview of the matrices mat_1 and mat_2:
> mat_1
     [,1] [,2]
[1,]    4    4
[2,]    2    2

> mat_2
     [,1] [,2]
[1,]    2    2
[2,]    1    1

OUTPUT:
     [,1] [,2]
[1,]    2    2
[2,]    2    2

·mat_1 * mat_2
·mat_1 / mat_2
·mat_1 - mat_2

KEY:mat_1 / mat_2
```
2018/7/11

**1.Select the output produced by the script.**
```
CODE：
mon <- c(9, 36, 2, 29, 44, 33)
mon[1]

·[1] 9
·[1] 44
·[1] 2

KEY:[1] 9
```
**2.Complete the script to produce the output shown.**
```
OUTPUT：
     [,1] [,2]
[1,]   21   22
[2,]   23   24
[3,]    1    2
[4,]    3    4

SCRIPT：
y <- 1:4
z <- 21:24
matrix(______, nrow = 4, byrow = TRUE)

·c(z,y)
·"z","y"
·y,z
·c(y,z)
·z,y
·c("y","z")

KEY:c(z, y)
```
**3.Which of the following selects the first element of the vector y?Select the correct option.**
```
·y[0]
·y["0"]
·y[1, 1]
·y[1]

KEY:y[1]
```
**4.Complete the script to produce the output shown.**
```
OUTPUT：
     [,1] [,2] [,3] [,4]
[1,]    5    7   13   15
[2,]    6    8   14   16

SCRIPT：
x <- 5:8
y <- 13:16
______(c(x, y), nrow = 2, byrow = FALSE)

KEY:matrix
```
**5.Complete the script to produce the output shown.**
```
Following is a preview of the data frame df:
OUTPUT:
    x  y
3  51 IL
4  45 NH
5  23 ND
6  50 NY
7  28 NM
8 100 AZ

SCRIPT:
_______(df)

·final
·tail_n
·last
·last_n
·tail

KEY:tail
```
**6.Select the script that produces the output shown.**
```
Following is a preview of the matrix x:
  P Q
A 1 2
B 3 4

OUTPUT:
P Q 
4 6 

·rowSums(x)
·colSums(x)
·rowMeans(x)

KEY:colSums(x)
```
2018/7/12

**1.Select the script that produces the output shown.**
```
Following is a preview of the dataframe df:
  x   y    z
1 H May 2010
2 N Oct 2015
3 T Mar 2018
4 W Aug 2017
5 V Feb 2019

OUTPUT:
[1] Oct Aug
Levels: Aug Feb Mar May Oct

·df[c(1, 4), "y"]
·df[c(2, 4), "y"]
·df[c(2, 3, 5), "y"]

KEY:df[c(2, 4), "y"]
```
**2.Complete the script to produce the output shown.**
```
OUTPUT：
  p r
x 1 2
y 3 4

SCRIPT：
matrix(
    1:4, nrow = 2, byrow = TRUE,
    dimnames = ______(c("x", "y"), c("p", "r"))
)

KEY:list
```
**3.Select the script that produces the output shown.**
```
Following is a preview of the matrix mat:
     [,1] [,2] [,3] [,4]
[1,]   21   25   29   33
[2,]   22   26   30   34
[3,]   23   27   31   35
[4,]   24   28   32   36

OUTPUT:
     [,1] [,2]
[1,]   31   23
[2,]   32   24

·mat[3:4, c(3, 1)]
·mat[c(2, 4), c(1, 2)]
·mat[c(1, 2), c(3, 1)]

KEY:mat[3:4, c(3, 1)]
```
**4.Complete the script to produce the output shown.**
```
OUTPUT：
   p  q
x  9 10
z 11 12

SCRIPT：
matrix(
    9:12, nrow = 2, byrow = TRUE,
    dimnames = list(c("x", "z"), _____)
)

KEY:c("p", "q")
```
**5.Select the output produced by the script.**
```
CODE:
x <- c(5, 1)
class(x)

·[1] "character"
·[1] "logical"
·[1] "numeric"

KEY:[1] "numeric"
```
**6.Complete the script to produce the output shown.**
```
Following is a preview of the dataframe products:
  item cost profit sold_out
1    A   50     15    FALSE
2    B   46      5     TRUE
3    B   28     10    FALSE
4    A   38     12    FALSE
5    B   20      5     TRUE

OUTPUT:
  item cost profit sold_out
1    A   50     15    FALSE
4    A   38     12    FALSE

SCRIPT:
subset(products, ______)

·profit>11
·profit<=18
·profit(12,15)
·profit %in% 12,15
·"profit<=11"
·profit=>11

KEY:profit>11
```
2018/7/18

**1.Complete the script to produce the output shown.**
```
Following is a preview of the matrix `x:
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6

OUTPUT:
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
[3,]   10   12   14

SCRIPT:
_______(x, c(10, 12, 14))

KEY: rbind
```
**2.The length of all the columns in a data frame is equal.Select the correct option.**
```
·False
·True
·Not necessarily true for all data frames.

KEY:True
```
**3.Complete the script to produce the output shown.**
```
OUTPUT：
[1] 12

SCRIPT：
x <- c(1, 5, 6)
# Add all the elements in x
________(x)

KEY:sum
```
**4.Select the output produced by the script.**
```
CODE:
x <- c(26, 18, 35)
x[order(x, decreasing = TRUE)]

·[1] 3 1 2
·[1] 35 26 18
·[1] 2 1 3

KEY:[1] 35 26 18
```
**5.Complete the script to produce the output shown.**
```
OUTPUT：
[1] 6

SCRIPT：
x <- c(1, 3, 2)
# Add all the elements in x
sum_______

KEY:(x)
```
**5.Select the script that produces the output shown.**
```
OUTPUT:
[1] 15 27 39

·x <- c(27, 15, 39)
order(x, decreasing = TRUE)
·x <- c(27, 15, 39)
x[order(x)]
·x <- c(27, 15, 39)
x[order(x, decreasing = TRUE)]

KEY:
x <- c(27, 15, 39)
x[order(x)]
```
**6.Select the output produced by the script.**
```
Following is a preview of the matrix x:
  P Q
A 1 2
B 3 4

CODE:
rowMeans(x)

·  A   B 
1.5 3.5 
·A B 
3 7 
·P Q 
4 6 

KEY:
 A   B 
1.5 3.5 
```
2018/7/19

**1.Complete the script to produce the output shown**
```
OUTPUT:
[1] unhappy unhappy happy  
Levels: unhappy < happy

SCRIPT:
mood <- c("unhappy", "unhappy", "happy")
factor(_____, levels = c("unhappy", "happy"), ordered = TRUE)

KEY:mood
```
**2.What is the data type of the variable y_1?Select the correct option.**
```
> str(df2)
'data.frame':    5 obs. of  5 variables:
 $ y_1: int  4 34 7 40 11
 $ y_2: num  30 34 8 15 24
 $ y_3: chr  "G" "I" "U" "Z" ...
 $ y_4: Factor w/ 5 levels "August","December",..: 4 1 2 3 5
 $ y_5: logi  TRUE FALSE TRUE TRUE TRUE

·character
·factor
·logical
·integer

KEY:integer
```
**3.Complete the script to produce the output shown.**
```
OUTPUT：
[1] bad  bad  good good
Levels: bad < good

SCRIPT：
review <- c("bad", "bad", "good", "good")
factor(review, levels = _____, ordered = TRUE)

KEY:"bad", "good"
```
**4.What is the data type of the variable s_2?Select the correct option.**
```
> str(df1)
'data.frame':    5 obs. of  5 variables:
 $ s_1: int  18 5 47 32 6
 $ s_2: num  44 28 23 15 48
 $ s_3: chr  "N" "B" "Z" "S" ...
 $ s_4: Factor w/ 5 levels "April","August",..: 1 4 3 2 5
 $ s_5: logi  FALSE TRUE TRUE TRUE FALSE

·logical
·factor
·integer
·numeric

KEY:numeric
```
**5.Complete the script to produce the output shown.**
```
OUTPUT：
     [,1] [,2]
[1,]    5    6
[2,]    7    8
[3,]   21   22
[4,]   23   24

SCRIPT：
x <- 5:8
y <- 21:24
matrix(______, nrow = 4, byrow = TRUE)

KEY:(x, y)
```
2018/7/20

**1.Complete the script to produce the output shown.**
```
OUTPUT:
$y1
[1] 5 6
$y2
[1] "A" "B"
$y3
[1] 10 11 12

SCRIPT:
lst <- list(5:6, c("A", "B"), 10:12)
names(lst) <- _____
lst

KEY:c("y1", "y2", "y3")
```
**2.Complete the script to produce the output shown.**
```
OUTPUT:
     [,1] [,2]
[1,]   17   18
[2,]   19   20
[3,]    1    2
[4,]    3    4

SCRIPT:
x <- 1:4
y <- 17:20
_____(c(y, x), nrow = 4, byrow = TRUE)

KEY:matrix
```
**3.Complete the script to produce the output shown.**
```
OUTPUT:
$p
[1] 5 6
$q
[1] "A" "B"
$r
[1] 10 11 12

SCRIPT:
lst <- list(5:6, c("A", "B"), 10:12)
names(______) <- c("p", "q", "r")
lst

KEY:lst
```
**4.Complete the script to produce the output shown.**
```
OUTPUT:
     [,1] [,2]
[1,]    3    5
[2,]    4    7
[3,]    2    8

SCRIPT:
______(c(3, 4, 2), c(5, 7, 8))

KEY:cbind
```
**5.Complete the script to produce the output shown.**
```
Following is a preview of the dataframe products:
  item cost profit sold_out
1    A   50     15    FALSE
2    B   46      5     TRUE
3    B   28     10    FALSE
4    A   38     12    FALSE
5    B   20      5     TRUE

OUTPUT:
  item cost profit sold_out
2    B   46      5     TRUE
3    B   28     10    FALSE
5    B   20      5     TRUE

SCRIPT:
subset(products,_____ )

KEY:item != "A"
```
**6.Select the correct option.**
```
What is the output of the following code?

vals <- c("medium", "low", "high", "low")
vals_fct <- factor(vals, levels = c("low", "medium", "high"), ordered = TRUE)
vals_fct[3] < vals_fct[4]

·TRUE
·FALSE
·NA (with a warning)
·An error

KEY:FALSE
```

