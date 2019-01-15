
-----

`contributor`: :100:

`question`: Given `y <- c(1, 2, 3.14, 4, 5)`, what will be returned if you type ` y` ?

```
A. 1 2 3.14 4 5
B. 1.0 2.0 3.14 4.0 5.0
C. 1.00 2.00 3.14 4.00 5.00
D. 1.000 2.000 3.140 4.000 5.000

```

`answer`: C

-----

-----

`contributor`: :satisfied:

`question`: 创建向量1 2 3 4 5 1 2 3 4 5 1 2 3 4 5 1 2 3 4 5 1 2 3 4 5
            和向量  0 0 0 0 0 1 1 1 1 1 2 2 2 2 2 3 3 3 3 3 4 4 4 4 4
            的公式分别是?
```
A. rep(1:5,5),rep(0:4,rep(5,5))
B. rep(1:5,5),rep(0:4,5)
C. rep(1:5,rep(5,5)),rep(0:4,rep(5,5))
D. rep(1:5,rep(5,5)),rep(0:4,5)
```

`answer`: A

-----

`contributor`: :satisfied:

`question`: path="D:/Mix/R",
            下列哪一种读取数据的方式是错误的？
```
A. datafile = paste0(path,"/data/demo_data.csv");xdat=read.csv(datafile,stringAsFactors=F)
B. datafile = paste(path,"data","demo_data.csv",seq="/");xdat=read.csv(datafile,stringAsFactors=F)
C. datafile = file.path(path,"data","demo_data.csv");xdat=read.csv(datafile,stringAsFactors=F)
D. datafile = file.path(path,"/data","/demo_data.csv");xdat=read.csv(datafile,stringAsFactors=F)
```

`answer`: D



-----

`contributor`: :see_no_evil:

`question`: 下列数据类型正确的优先级别是（ ）

```
A. integer<logical<numeric<character
B. numeric<logical<numeric<character
C. logical<integer<character<numeric
D. logical<integer<numeric<character

```

`answer`: D

-----

-----

`contributor`: :cherries:

`question`:通过sample(6:10)创建一向量xvec=c(10,7,8,9,6),order(xvec)的输出结果是

```
A. 10 7 8 9 6
B. 5 2 3 4 1
C. 5 3 2 1 4
D. 6 7 8 9 10

```

`answer`: B

-----
-----

`contributor`: :cherries:

`question`:class(1.0:4)，class(1.1:4)输出结果分别是

```
A. "integer" "numeric"
B. "numeric" "numeric"
C. "character" "numeric"

```

`answer`: A

-----

-----

`contributor`: :cherries:

`question`:创建一向量a=c("abcd","ab cd"),nchar(a);length(a)的结果是

```
A. [1] 2 
   [1] 4 5
B. [1] 4 5
   [1] 2
C. [1] 4 4
   [1] 2
D. [1] 2 
   [1] 4 4
```

`answer`: B

-----

-----

`contributor`: :cherries:

`question`:创建向量var1=c(2,3,4,5),var2=c("a","b","c","d"),dat=cbind(var1,var2),lst=list(var1,var2,dat),lst[[3]][1]与lst[[c(3,1)]]的结果是

```
A. [1] "2" "3" "4" "5"
   [1] "2"
B. [1] "2" "3" "4" "5"
   [2] "2" "3" "4" "5"
C.  var1 
[1,] "2"   
[2,] "3"   
[3,] "4"   
[4,] "5"  
D.  "2"  "2"
```

`answer`: D

-----

-----

`contributor`: :cherries:

`question`:创建向量var1=c(2,3,4),var2=c("b","d","d"),dat=data.frame(var1,var2),class(cbind(dat,c(1:3)))的结果是

```
A. "data.frame"
B. "matrix"
C. "list"
D. "factor"
```

`answer`:A