## Step1 - 问题诊断
1. 关闭并重启RStudio（必须首先关闭RStudio）。
2. 重启RStudio后，检查右上角的 **Environment**。如果这里是空的（没有存储任何的数据或方程等）`TODO: add a graph`，则通过了这一步的检查。如果 **Environment** 不为空，在 **R Console** 里，你应该还可以看到下面这样的文字。这说明你以前在退出RStudio的时候，曾经不小心保存过R的workspace里面的内容，因此在R的默认目录下产生了`.RData`这个隐藏文件。
```
[Workspace loaded from ~/.RData]
```
3. 在左下角的 **R Console** 里面输入 `1+1`。然后点击键盘上的向上键查看历史记录。如果这里你看不到除`1+1`以外从前使用过的命令，则通过了这一步的检查。否则说明你曾经不小心保存过R的workspace里面的内容，因此在R的默认目录下产生了`.Rhistory`这个隐藏文件。
4. 如果1.2与1.3两步都通过了，请直接跳转至 **Step3**，否则请进入**Step2**。如果你不确信是否通过，也请进入**Step2**。

## Step2 - 问题解决
1. 在 **R Console** 里输入`getwd()`获取R当前的默认路径。记录下这个路径。然后退出RStudio（必须退出RStudio）。
```
> getwd()
[1] "C:/Users/9/Documents"
```
2. 在Windows系统中，使用 **window+R** 快捷键打开cmd命令面板。在MacOS系统中，使用 **option+command+空格** 调出spotlight search。
3. Windows用户在cmd命令面板中输入 **PowerShell** 并回车，打开Shell。MacOS用户输入 **terminal** 并回车，打开Shell。
4. 在Shell中输入`pwd`找出Windows/MacOS系统当前的默认路径 (Note: `pwd` means print working direction)。
```
$ pwd
C:\User\9
```
5. 使用`cd`命令把Windows/MacOS默认路径更改至R的默认路径。`cd`后面所的路径就是2.1中`getwd()`所得到的路径。（Note："cd" means change direction)
```
$ cd "C:/Users/9/Documents"
```
5. 在Shell中输入`ls`显现该路径下的所有文件夹。此时，我们应该可以看到`.Rhistory`和`.RData`这两个文件。(Note:"ls" means list)
```
$ ls
```
6. 依次删除`.Rhistory`和`.RData`这两个隐藏文件
```
$ rm .Rhistory
$ rm .RData
```
6. 再次输入 **ls** 回车显示该路径下的所有文件确认后缀是.Rhistory和.RData的文件是否删除
```
$ ls
```
## Step3 - 测试
1. 重新打开Rstudio，右上角的**Environment**中现在应为空。
2. 在 **R Console** 中输入`1+1`，然后点击键盘上的向上键查看历史记录。应该看不到任何`1+1`以外的历史记录。


