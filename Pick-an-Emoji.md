Follow the instructions below to find 5 good emojis. We will pick one to represent you.

1. Take a look at available emojis [listed here](https://www.webpagefx.com/tools/emoji-cheat-sheet/)

2. Pick one emoji, e.g. `:smile:`

3. Test if GitHub accepts it. 

    (a) go to [this sandbox](https://github.com/Wenliang-He/quantbook/wiki/sandbox) on GitHub
    (b) press `Edit` next to `New Page` on the left of the title 
    (c) type in the emoji of your choice, e.g. `:smile:`, and see if it appears
    (d) either `Save Page` or close the page directly without saving it

4. Test if R Markdown accepts it. 

    (a) open your RStudio
    (b) install and load the `emo` package by typing the following two lines of code shown below into your R console
    (c) type in R console `emo::ji("smile")` andd see if it appears

```
# you only need to run the following code once
devtools::install_github("hadley/emo")  # install the "emo" package
library(emo)  # load the "emo" package so you can use it

```

5. If both GitHub and R Markdown show the same emoji, you get one good choice. 

6. Repeat the previous process until you find 5 good choices. 
