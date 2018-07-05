## Step 1：Set working directions
When you open RStudio, the first thing you need do is to `set working directory`, so that you can quickly find where you store your data. Use `setwd()` to set the direction. Type the following into the `R Script`
```
setwd("E:/R/history")
```
## Step 2: Install swirl
This is the most commonly used method to install R packages. In the following, we will install the `swirl` package. In R console, simply type：
```
> install.packages("swirl")
```
Note that the `>`symbol at the beginning of the line is R's prompt for you type something into the console. We include it here so you know that this command is to be typed into the console and not elsewhere. The part you type begins after` >`.

Note, the input **must** be a string. One argument that is oftentimes added is `dependencies=TRUE` as in
```
install.packages("swirl", dependencies=TRUE)
```
By default, `dependencies=NA` which means `c("Depends", "Imports", "LinkingTo")`. Setting `dependencies=TRUE` adds `"Suggests"` to the previous list, which tells R to install all the packages needed to run a package, their examples, tests and vignettes.

## Step 3: Start swirl

This is the only step that you will repeat every time you want to run swirl. After you load the package using the `library() `function. Then you will call the function that starts the magic! Type the following, pressing Enter after each line:
```
> library("swirl")
> swirl()

```
Note: If you encounter problems during you proceeding Step2 or Step3, click [here](https://github.com/Wenliang-He/quantbook/wiki/Tutorial:-install-packages) for solutions.

## Step 4: Install an interactive course

The first time you start swirl, you'll be prompted to install a course. You can either install one of the recommended courses or visit  [course repository](https://github.com/swirldev/swirl_courses#swirl-courses) for more options. There are even more courses available from the [Swirl Course Network](http://swirlstats.com/scn/).

In the following, we will install the R Programming course and use it as an example to illustrate the process. 

When you run ` swirl()`, R will ask you to enter a name and just type your name after the sentence. Then press **Enter**.
```
What shall I call you? Jingtao
```
When you see "..." in the R console, Press **Enter** to continue the processing.
```
...  <-- That's your cue to press Enter to continue
```
R will continue asking you to make a selection. Choose whatever you like, cause they lead to the same direction. Don't forget to press **Enter** key after you made you choice.

```
Select 1, 2, or 3 and press Enter 

1: Continue.
2: Proceed.
3: Let's get going!

Selection:1
```
You will see some tips R provided. take a look at this tips. The following are some of importaance.
``` 
-- Typing skip() allows you to skip the current question.
-- Typing play() lets you experiment with R on your own; swirl will ignore what you do...
-- UNTIL you type nxt() which will regain swirl's attention.
-- Typing bye() causes swirl to exit. Your progress will be saved.
-- Typing main() returns you to swirl's main menu.
-- Typing info() displays these options again.
```
Press **Enter** when you see ellipsis "..." And then press 1 to choose a course.
```
1: R Programming
2: Take me to the swirl course repository!

Selection: 1
```
After you choose R Programming course, you will be asked to select a lesson. Input the course number in the console and now you can start to learn that lesson. For exmaple, now I want to learn lesson 1:  Basic Building Blocks
```
 Please choose a lesson, or type 0 to return to course menu.

 1: Basic Building Blocks      2: Workspace and Files        3: Sequences of Numbers    
 4: Vectors                    5: Missing Values             6: Subsetting Vectors      
 7: Matrices and Data Frames   8: Logic                      9: Functions               
10: lapply and sapply         11: vapply and tapply         12: Looking at Data         
13: Simulation                14: Dates and Times           15: Base Graphics   

Selection: 1
```
You will see a progress bar and tutorial during your processing.
```
 |                                                                                  |   0%

| In this lesson, we will explore some basic building blocks of the R programming language.
```
You can press enter to continue.
If a question is difficult for you you, you can type `skip()` in the console. We mention it before when we learn its tips. And if you feel tired and want to have a break, type `play()`. You can find this detiled tips by typing `info()`.
When the progress bar reaches 100%, that means you have finished learning this lesson. R will ask if you like to receive credit. Choose No.
```
Would you like to receive credit for completing this course on Coursera.org?

1: Yes
2: No

Selection: 2
```
Now, you are asked to choose another lesson or you can type 0 to swirl.
If you want to save the history , type `savehistory("Jingtao_Wu_01.Rhistory")` in the console. The operating record will be saved in the specific fold. Remember that the file name you put in the `savehistory()` must have the suffix `.Rhistory`

## Step 5: Have fun!
Study hard and get  :100: !
