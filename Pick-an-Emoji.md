Follow the instructions below to find 5 good emojis. We will pick one to represent you.

1. Take a look at available emojis [listed here](https://www.webpagefx.com/tools/emoji-cheat-sheet/)

2. Pick one emoji, e.g. `:smile:`

3. Test if GitHub accepts it

  - go to [this sandbox](https://github.com/Wenliang-He/quantbook/wiki/sandbox) on GitHub  
  - press `Edit` next to `New Page` on the left of the title  
  - type in the emoji of your choice, e.g. `:smile:`, and see if it appears  
  - leave or close the page directly without saving it  (you do NOT need to press `Save Page`)

4. Test if R Markdown accepts it. 

  - open your RStudio  
  - install and load the `emo` package by typing the following two lines of code shown below into your R console  
```
# you only need to run the following code once
devtools::install_github("hadley/emo")  # install the "emo" package
library(emo)  # load the "emo" package so you can use it
```
  - type in R console `emo::ji("smile")` and see if it appears

5. If both GitHub and R Markdown show the same emoji, you get one good choice. 

6. Repeat the previous process until you find 5 good ones. 
