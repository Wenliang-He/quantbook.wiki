---
title: Editing Tutorial: Markdown
output:
  html_document:
    toc: true
---

## Introduction

## Headings
    headings*   2
    
##  List  
    Bullet or numbered(4) lists*  2 
    Nested Lists  2
    Task lists    2
    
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

## Mathematical symbol （全部来自4）
    Algebraic representation*
    Operative symbol 运算符号*(array矩阵表示）
    Mathematical formula* 数学公式
    Mathematical symbols（如向量箭头等，矢量表示）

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







