==highlight==


|Dlevel|meaning|
|---|---|
|0|completion check|
|1|formative feedback|
|2|quiz|
|3-5|exam|
 
## Wenliang He
- Given that the following code are valid, how many statements are likely to be true?
`Ktag`: intro::function-vs-data
`Dlevel`: 1

```
aname()
bname
cname[1:4]
dname[[1]]
```
- aname is a function
- cname could be a vector, matrix, data.frame, or list
- dname could be a vector, matrix, data.frame, or list
- dname could be a vector, matrix, data.frame, or list, but most likely to be a list 


Ans: 
4

- Which of the following statements would result in an error?
- How many of the following statements would result in an error?
`Ktag`: intro::help
`Dlevel`: 2

```
help(sum)
help("sum")
?sum
?"sum"
help.search(sum)
help.search("sum")
help.search(column sum)
help.search("column sum")
??sum
??"sum"
??column sum
??"column sum"
?%%
?"%%"
??%%
??"%%"
```

Ans: 
help.search(sum)
help.search(column sum)
??column sum
?%%
??%%

Ans: 
5

- Which of the following would report an error?
`Ktag`: atomic-dtype::logical
`Dlevel`: 0

```
True
TRUE
T
F
```
Ans:
True

- Which of the following is not an integer? 
`Ktag`: atomic-dtype::integer
`Dlevel`: 0-3
```
2
2L
as.integer(2)
seq(4)[2]
c(1:4)[2]
```

Ans: 
2

- which of the following would evaluate as TRUE?
```
is.na(NA)
is.na(NaN)
is.na(Inf)
is.nan(NA)
is.nan(NaN)
is.nan(Inf)
is.finite(NA)
is.finite(NaN)
is.finite(Inf)
is.infinite(NA)
is.infinite(NaN)
is.infinite(Inf)
```

Ans:
is.na(NA)
is.na(NaN)
is.nan(NaN)
is.infinite(Inf)

- Given x <- c(1, 2, NA, NaN, Inf, -Inf), which of the following command would result in c(1,2)?
```
x[is.finite(x)]
x[ !( is.na(x) | is.infinite(x) ) ]
x[ !is.na(x) & !is.infinite(x) ]
x[ !is.na(x) & !is.nan(x) & !is.infinite(x) ]
x[ !(is.na(x) | is.nan(x) | is.infinite(x)) ]
```
Ans:

all

- which of the following will NOT return 2 (does not matter if it's integer or numeric)?
`Ktag`: atomic-dtype::forcible-conversion::to-integer, sum(), round(), floor(), ceiling()


```
as.integer(2.0001)
as.integer(2.9999)
as.integer("2")
as.integer("2.0")
as.integer("2.1")
as.integer("two")
sum(c(T,T))
round(2.4999)
floor(2.0001)
floor(2.9999)
ceiling(1.0001)
ceiling(1.9999)
```

Ans:
as.integer("two")


- which of 


## Mengying-Zhan

## Siyuan-Cheng

## Zihao-Pan

## Zi-Jun-Wang