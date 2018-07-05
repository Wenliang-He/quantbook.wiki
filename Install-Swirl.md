## Step 1：Set working directions
When you open RStudio and create an R script, the first thing you need to do is to set the **working directory**, where you will read in and store your data and code. Use `setwd()` to set the working directory by typing the following into your R script and running it.
```
> setwd("E:/R/history")
```
Note that the `>`symbol at the beginning of the line is R's prompt for you type something into the console. We include it here so you know that this command is to be typed into the console and not elsewhere. The part you type begins after` >`.

## Step 2: Install swirl
The most commonly used method is to install an R package using the `install.package()` function. In your R console, simply type：
```
> install.packages("swirl")
```

## Step 3: Start swirl

This is the only step that you will repeat every time you want to run swirl. After you load the package using the `library()` function, call the `swirl()` function to start the magic! 
```
> library("swirl")
> swirl()
```
Note: If you encounter problems in Step 2 or Step 3, click [here](https://github.com/Wenliang-He/quantbook/wiki/Tutorial:-install-packages) for solutions.

## Step 4: Install an interactive course

The first time you start swirl, you'll be prompted to install a course. You can either install one of the recommended courses or visit  [course repository](https://github.com/swirldev/swirl_courses#swirl-courses) for more options. There are even more courses available from the [Swirl Course Network](http://swirlstats.com/scn/).

In the following, we will install the R Programming course and use it as an example to illustrate the process. 

When you run `swirl()`, R will ask you to enter a name and just type your name after the sentence. Then press **Enter**.
```
What shall I call you? Jingtao
```
When you see "..." in the R console, Press **Enter** to continue the processing.
```
...  <-- That's your cue to press Enter to continue
```
R will continue asking you to make a selection. Choose whatever you like, because they will lead to the same result. Don't forget to press **Enter** after you make a choice.

```
Select 1, 2, or 3 and press Enter 

1: Continue.
2: Proceed.
3: Let's get going!

Selection:1
```
You will see some tips for using swirl. 
``` 
-- Typing skip() allows you to skip the current question.
-- Typing play() lets you experiment with R on your own; swirl will ignore what you do...
-- UNTIL you type nxt() which will regain swirl's attention.
-- Typing bye() causes swirl to exit. Your progress will be saved.
-- Typing main() returns you to swirl's main menu.
-- Typing info() displays these options again.
```
The most important ones are `skip()`, `play()`, `nxt()`, and `bye()`. If you get stuck with a difficult question and would like to skip it for the present, type `skip()` in the R console. Alternatively if you want to pause swirl and take a break, type `play()` and later use `nxt()` to come back to the section where you left off (`nxt` is short for _next_). Use `bye()` to quit swirl at any point and use `info()` to see these tips again.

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
You can press enter to continue. Feel free to use `skip()` to skip the questions if got stuck. When the progress bar reaches 100%, that means you have finished learning this lesson. R will ask if you like to receive credit. Choose No.
```
Would you like to receive credit for completing this course on Coursera.org?

1: Yes
2: No

Selection: 2
```
Now, you are asked to choose another lesson or you can type 0 to quit swirl.
If you want to save the history , type `savehistory("Jingtao_Wu_01.Rhistory")` in the console. The operating record will be saved in the working directory you specified in Step 1. Remember that the file name you put in the `savehistory()` must have the suffix `.Rhistory`. 

## Step 5: Have fun!
Study hard and get  :100: !
