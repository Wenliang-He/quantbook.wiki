Before we proceed to learn the Markdown or R Markdown language. Let us install the [editR](https://github.com/swarm-lab/editR) package first. editR is a R Markdown editor with instant previewing capacity such that you do not have to repeatedly `knit` it to see the outcome. In your R console, type
```
if (!require("devtools")) install.packages("devtools")
devtools::install_github("trestletech/shinyAce")
devtools::install_github("swarm-lab/editR")
```

After the package is properly installed, load it in R and run it. 
```
library(editR)
editR()
```
An interactive prompt will come up and you can use it to open your R Markdown script. Enjoy the instant previewing! 😄

## heading
To create a heading, add one to six # symbols before your heading text. The number of # you use will determine the size of the heading.

```
# The largest heading
## The second largest heading
###### The smallest heading

```

# The largest heading
## The second largest heading
###### The smallest heading

## Italics, Boldface

Text to be _italicized_ goes inside _a single set of underscores_ or
*asterisks*.  Text to be **boldfaced** goes inside a __double set of
underscores__ or **asterisks**.

```
Text to be _italicized_ goes inside _a single set of underscores_ or *asterisks*.  Text to be **boldfaced** goes inside a __double set of underscores__  or **asterisks**.
```
## Quotations

Set-off quoted paragraphs are indicated by an initial `>`:

> In fact, all epistemological value of the theory of probability is based on this: that large-scale random phenomena in their collective action create strict, nonrandom regularity.  [Gnedenko and Kolmogorov, _Limit Distributions for Sums of Independent Random Variables_, p. 1]

```
> In fact, all epistemological value of the theory of probability is based on this: that large-scale random phenomena in their collective action create strict, nonrandom regularity.  [Gnedenko and Kolmogorov, _Limit Distributions for Sums of Independent Random Variables_, p. 1]
```

## Lists

You can make an unordered list by preceding one or more lines of text with  `-`  or  `*`.

###Nested Lists

You can create a nested list by indenting one or more list items below another item.

To create a nested list using the web editor on GitHub or a text editor that uses a monospaced font, like  [Atom](https://atom.io/), you can align your list visually. Type space characters in front of your nested list item, until the list marker character (`-`  or  `*`) lies directly below the first character of the text in the item above it.

```
1. First list item
     - First nested list item
     - Second nested list item
```
1. First list item
    - First nested list item
    - Second nested list item
    
### Bullet Lists

* This is a list marked where items are marked with bullet points.
* Each item in the list should start with a `*` (asterisk) character, or a single dash (`-`).
* Each item should also be on a new line.
    + Indent lines and begin them with `+` for sub-bullets.
    + Sub-sub-bullet aren't really a thing in R Markdown.

### Numbered lists

1. Lines which begin with a numeral (0--9), followed by a period, will usually be interpreted as items in a numbered list.
2. R Markdown handles the numbering in what it renders automatically.
2. This can be handy when you lose count or don't update the numbers yourself when editing.  (Look carefully at the .Rmd file for this item.)
    a. Sub-lists of numbered lists, with letters for sub-items, are a thing.
    b. They are however a fragile thing, which you'd better not push too hard.


    
## Text  processing
### Styling text 

| style   |  syntax   |  example  |  output  |
|---|---|---|---|
| Bold | `** **` or `__ __` | `**This is bold text**` | **This is bold text** |
| Italic | `* *` or `_ _` | `*This text is italicized*` |*This text is italicized* |
|strikethrough|`~~ ~~`|`~~This was mistaken text~~`| ~~This was mistaken text~~|
| Bold and italic | `** **`and `_ _` | ` **This text is _extremely_ important**` |**This text is _extremely_ important**|

### Specific symbol
First is about how to deal with the location of text:
Inline equation:
```
$equation$
```
Display equation:
```
$$ equation $$
```
![](http://m.qpic.cn/psb?/V12o68ZX329jjS/3PP4zNelTPQjkIn54idt4lx26IjizuhGr9Ak33r7xBQ!/b/dEUBAAAAAAAA&bo=AgE7AAAAAAADBxo!&rf=viewer_4)


Second is how to show  * 

```
Let's rename \*our-new-project\* to \*our-old-project\*.
```

Let's rename \*our-new-project\* to \*our-old-project\*.

### Quoting code
You can call out code or a command within a sentence with single backticks.
 
The text within the backticks will not be formatted.

![](http://m.qpic.cn/psb?/V12o68ZX329jjS/Uke*LW.vnVCXd*IdCCodmNkZx1oK03.MtX.TMEVk.FY!/b/dPMAAAAAAAAA&bo=uAIhAAAAAAADB7k!&rf=viewer_4)


**Use `git status` to list all new or modified files that haven't yet been committed**.


To format code or text into its own distinct block, use triple backticks.

Some basic Git commands are:

![ ](http://a2.qpic.cn/psb?/V12o68ZX329jjS/4f7OS4aBGUifW9sNT2U.1czbyEpkxTbQced73wxmRaM!/b/dDEBAAAAAAAA&ek=1&kp=1&pt=0&bo=DgFYAAAAAAADF2U!&tl=1&vuin=2252808380&tm=1530597600&sce=60-2-2&rf=viewer_4)


**Some basic Git commands are:**

```
git status
git add
git commit

```
### Quoting text

You can quote text with a >

In the words of Abraham Lincoln:

![ ](http://m.qpic.cn/psb?/V12o68ZX329jjS/Ol.0aCWHexL8Ue5KwA.VYFTuLiT*zCVSPNHV20bRvTg!/b/dEABAAAAAAAA&bo=sQAWAAAAAAADB4U!&rf=viewer_4)

> Pardon my French

**`Tip: When viewing a conversation, you can automatically quote text in a reply by highlighting the text, then typing r. For more information, see "Using keyboard shortcuts."`**

### breaks

To insert a break between paragraphs, include a single completely blank line.

To force a line break, put *two* blank
spaces at the end of a line.

![](http://m.qpic.cn/psb?/V12o68ZX329jjS/eYaMU*BjJxaFL5RAGST3Cm0KXPU6NeaBfBzjylMdF*c!/b/dDABAAAAAAAA&bo=EQNpAAAAAAADB1k!&rf=viewer_4)

## Mathematical symbol
### Algebraic representation*
|Code|Effect|
|:---|:---|
|`$X_i$`|$X_i$|
|`$X_{i}$`|$X_{i}$|
|`$x_{i+1}$`|$x_{i+1}$|
|`$x^2$`|$x^2$|
|`$x^{2/3}$`|$x^{2/3}$|
|`$x_i^2$`|$x_i^2$|
|`$x^2_i$`|$x^2_i$|
|`$\sqrt{x}$`|$\sqrt{x}$|
|`$\sqrt[^n]{x}$`|$\sqrt[^n]{x}$|
|`$\frac{2}{3}$`|$\frac{2}{3}$|
|`$\frac{y}{x}$`|$\frac{y}{x}$|
|`$\binom{n}{k}$`|$\binom{n}{k}$|
|`$\pm$`|$\pm$|
|`$\mp$`|$\mp$|
### Operative symbol 运算符号*
|Code|Effect|
|:---|:---|
|`$\times$`|$\times$|
|`$\div$`|$\div$|
|`$=$`|$=$|
|`$\ne$`|$\ne$|
|`$\le$`|$\le$|
|`$\ge$`|$\ge$|
|`$\ll$`|$\ll$|
|`$\gg$`|$\gg$|
|`$\approx$`|$\approx$|
|`$\sim$`|$\sim$|
|`$\equiv$`|$\equiv$|
|`$\cong$`|$\cong$|
|`$\propto$`|$\propto$|
### Mathematical formula*
|Code|Effect|
|:---|:---|
|`$\cos$`|$\cos$|
|`$\sin$`|$\sin$|
|`$\exp(x)$`|$\exp(x)$|
|`$dx$`|$dx$|
|`$\lim$`|$\lim$|
|`$\partial{x}$`|$\partial{x}$|
|`$\int$`|$\int$|
|`$\oint$`|$\oint$|
|`$\iint$`|$\iint$|
|`$\idotsint$`|$\idotsint$|
|`$\int\limits_a^b$`|$\int\limits_a^b$|
|`$\int y\, \mathrm{d}x$`|$\int y\, \mathrm{d}x$|
|`$\sum$`|$\sum$|
|`$\prod$`|$\prod$|
|`$\coprod$`|$\coprod$|
|`$\bigoplus$`|$\bigoplus$|
|`$\bigotimes$`|$\bigotimes$|
|`$\bigodot$`|$\bigodot$|
|`$\bigotimes$`|$\bigotimes$|
|`$\nexists$`|$\nexists$|
|`$\cup$`|$\cup$|
|`$\cap$`|$\cap$|
|`$\biguplus$`|$\biguplus$|
|`$\bigsqcup$`|$\bigsqcup$|
|`$\bigvee$`|$\bigvee$|
|`$\bigwedge$`|$\bigwedge$|
|`$\in$`|$\in$|
|`$\ni$`|$\ni$|
|`$\emptyset $`|$\emptyset$|
### Mathematical symbols
|Code|Effect|
|:---|:---|
|`$\alpha$`|$\alpha$|
|`$A$`|$A$|
|`$\beta$`|$\beta$|
|`$\gamma$`|$\gamma$|
|`$\Gamma$`|$\Gamma$|
|`$\pi$`|$\pi$|
|`$\Pi$`|$\Pi$|
|`$\phi$`|$\phi$|
|`$\Phi$`|$\Phi$|
|`$\varphi$`|$\varphi$|
|`$\theta$`|$\theta$|
|`$\forall$`|$\forall$|
|`$\exists$`|$\exists$|
|`$\therefore$`|$\therefore$|
|`$\cdot$`|$\cdot$|
|`$\cdots$`|$\cdots$|
|`$\dots$`|$\dots$|
|`$\ldots$`|$\ldots$|
|`$\vdots$`|$\vdots$|
|`$\ddots$`|$\ddots$|
|`$\bullet$`|$\bullet$|
|`$\dot A$`|$\dot A$|
|`$\dot\forall$`|$\dot\forall$|
|`$\to$`|$\to$|
|`$\rightarrow$`|$\rightarrow$|
|`$\gets$`|$\gets$|
|`$\leftarrow$`|$\leftarrow$|
|`$\uparrow$`|$\uparrow$|
|`$\downarrow$`|$\downarrow$|
|`$\leftrightarrow$`|$\leftrightarrow$|
|`$\overset{iid}{\sim}$`|$\overset{iid}{\sim}$|
|`$\underset{(1)}{=}$`|$\underset{(1)}{=}$|
|`$\underset{\text{below}}{\overset{\text{above}}{=}}$`|$\underset{\text{below}}{\overset{\text{above}}{=}}$|
|`$\nabla$`|$\nabla$|
|`$\infty$`|$\infty$|
|`$\boldsymbol{s}$`|$\boldsymbol{s}$|
|`$\mathbf{s}$`|$\mathbf{s}$|
|`$hat{a}$`|$hat{a}$|
|`$\bar{a}$`|$\bar{a}$|
|`$\grave{a}$`|$\grave{a}$|
|`$\acute{a}$`|$\acute{a}$|
|`$\dot{a}$`|$\dot{a}$|
|`$\ddot{a}$`|$\ddot{a}$|
|`$\ddot{a}$`|$\ddot{a}$|
|`$\mathring{a}$`|$\mathring{a}$|
|`$\overrightarrow{AB}$`|$\overrightarrow{AB}$|
|`$\overline{aaa}$`|$\overline{aaa}$|
|`$\check{a}$`|$\check{a}$|
|`$\vec{a}$`|$\vec{a}$|
|`$\underline{a}$`|$\underline{a}$|
|`$(a)$`|$(a)$|
|`$[a]$`|$[a]$|
|`$\langle f \rangle$`|$\langle f \rangle$|
|`$\lfloor f \rfloor$`|$\lfloor f \rfloor$|
|`$\lceil f \rceil$`|$\lceil f \rceil$|
|`$\ulcorner f \urcorner$`|$\ulcorner f \urcorner$|

##  Diagramming
### table
```
| style   |  syntax   |  example  |  
|---|---|---|
| jinse | yinse | guoji| 
| Italic | `* *` or `_ _` | `*This text is italicized*` |
|strikethrough|`~~ ~~`|`~~This was mistaken text~~`| 
```
|order|name|producing area|price|
|---|---|---|---|
|1|banana|hainan|2￥/kg|
|2|apple|baishui|4￥/kg|
|3|mango|zhangzhou|8￥/kg|
|4|grape|Turpan|10￥/kg|
|5|watermelon|jinhua|1￥/kg|

### Pictureit

        
## Links
### Web links 
You can create an inline link by wrapping link text in brackets [ ], and then wrapping the URL in parentheses ( ). 
 
```
You can visit [Baidu](https://www.baidu.com/).
[Flowers](http://pic25.nipic.com/20121120/4908302_171514250000_2.jpg) are in full bloom.
```
**Let's see what happens：** You can visit [Baidu](https://www.baidu.com/). 
[Flowers](http://pic25.nipic.com/20121120/4908302_171514250000_2.jpg) are in full bloom.

And you can display images directly by linking them,like this picture.
```
![ ](http://pic25.nipic.com/20121120/4908302_171514250000_2.jpg)
```
**Let's see what happens:**![ ](http://pic25.nipic.com/20121120/4908302_171514250000_2.jpg)

### Relative links
You can define relative links and image paths in your rendered files to help readers navigate to other files in your repository.
```
[guidelines] http://www.statpower.net/Content/310/R%20Stuff/SampleMarkdown.Rmd
```
**Let's see what happens：**[guidelines]http://www.statpower.net/Content/310/R%20Stuff/SampleMarkdown.Rmd

### Section links
You can link directly to a section in a rendered file by hovering over the section heading to expose the link:







