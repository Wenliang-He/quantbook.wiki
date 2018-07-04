## Step1 - 问题诊断
- 关闭RStuido（非常重要，必须关闭并重启RStudio）。
- 重新打开RStudio。右上角的 **Environment** 应当是空的，里面没有任何objects`TODO: add a graph`。如果为空，请直接跳转至 **Step3**。
- 如果 **Environment** 不为空，在 **R Console** 里，你应该可以看到下面这样的文字。这说明你在前面曾经不小心保存过R的workspace里面的内容。
```
[Workspace loaded from ~/.RData]
```

## Step2
1. 在 **R Console** 里输入`getwd()`获取R当前的默认路径。记住这个路径。
```
> getwd()
[1] "C:/Users/9/Documents"
```
2. 在Windows系统中，使用 **window+R** 快捷键打开cmd命令面板。
3. 在cmd命令面板中输入 **PowerShell** 打开Shell。
3. 在Shell中输入`pwd`找出Windows系统当前的默认路径 (Note: `pwd` means print working direction)。
```
$ pwd
C:\User\9
```
4. 使用`cd`命令把Windows默认路径更改至R的默认路径。`cd`后面所的路径就是2.1中`getwd()`所得到的路径。（Note："cd" means change direction)
```
$ cd "C:/Users/9/Documents"
```
5. 在Shell中输入`ls`显现该路径下的所有文件夹。(Note:"ls" means list)
```
$ ls
```
* 依次输入 *rm .Rhistory* 和 *rm .RData* 删除后缀是.Rhistory和.RData的文件
```
$ rm .Rhistory
$ rm .RData
```
6. 再次输入 **ls** 回车显示该路径下的所有文件确认后缀是.Rhistory和.RData的文件是否删除
```
$ ls
```
## Step3 
* 重新打开Rstudio，右上角的**Environment**中现在应为空，如果不为空，重复**Step2**。


