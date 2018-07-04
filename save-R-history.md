## Step1
- 打开Rstudio如果在右上角的Environment中看到已有objects，则说明之前已把这些objects存在workspace里。你需要进行以下操作把它删除。
- 输入 **getwd()** 获取文件所在的路径
```
[Workspace loaded from ~/.RData]
>getwd()
[1] "C:/Users/9/Documents"

```
## Step2
* 在windows系统中 **window+R** 键打开cmd命令面板，在面板中输入 **PowerShell** 点击确认。
* 在PowerShell面板中输入 **pwd** 再回车,则会显示系统路径 (Note: "pwd" means print working direction)
```
PS C:\User\9>pwd
Path
----
PS C:\User\9
```
* 在PowerShell面板中输入 **cd "C:/Users/9/Documents"** 回车则会更改至指定路径。""中的路径填你们自己getwd()得到的路径。
（Note："cd" means change direction)
```
PS C:\User\9> cd "C:/Users/9/Documents"
```
* 在PowerShell面板中输入 **ls** 回车则会显现该路径下的所有文件夹。(Note:"ls" means list)
```
PS C:/Users/9/Documents>ls
```
* 依次输入 *rm .Rhistory* 和 *rm .RData* 删除后缀是.Rhistory和.RData的文件
```
PS C:/Users/9/Documents>rm .Rhistory
PS C:/Users/9/Documents>rm .RData
```
* 再次输入 **ls** 回车显示该路径下的所有文件确认后缀是.Rhistory和.RData的文件是否删除
```
PS C:/Users/9/Documents>ls
```
## Step3 
* 回到Rstudio查看右上角的Environment中是否还有objects。
