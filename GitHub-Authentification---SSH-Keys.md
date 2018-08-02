

```
$ git config --global user.name "Wenliang-He"
$ git config --global user.email "hewenliang@gmail.com"
```

### generate the private-public key pair (two keys)

1. Check to see if we have any existing SSH keys.

Use the following command to list out all existing public and private key pairs. 

```
$ ls ~/.ssh
```

If no keys exist, you will see the following. 

```
ls: .ssh: No such file or directory
``` 

Otherwise, we will see, e.g., `id_rsa` and `id_rsa.pub`.

```
config    id_rsa    id_rsa.pub  known_hosts
```

2. Generate the private-public key pair. 

```
$ ssh-keygen -t rsa -C "hewenliang@gmail.com"
```

The shell will prompt you to enter the path for storing the keys. Press `Enter` to use the default setting `~/.ssh/id_rsa`, which is good enough. 
```
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/Wen/.ssh/id_rsa): 
```

After telling you new directory `.ssh` has been created, the shell would prompt you to enter a password. We do not need to create a password for this, just press `Enter` twice. 
```
Created directory '/Users/Wen/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again: 
```

Then the shell would display the following contents as a sign of success. 
```
Your identification has been saved in /Users/Wen/.ssh/id_rsa.
Your public key has been saved in /Users/Wen/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:ISOGTVY6iIMIDm+/qKXhbybzzEGd4edq/Ryt0TONQn8 hewenliang@gmail.com
The key's randomart image is:
+---[RSA 2048]----+
|o   o..          |
|*o * .           |
|=.= *.o .        |
| o ooooo .       |
|   ..+ .S.       |
|  .. .o . + o    |
|. o.. .. + B E   |
|.Boo..... = +    |
|o.B=..  .+       |
+----[SHA256]-----+

```

### add the key on GitHub

1. Copy the contents of the public key to clickboard.

```
$ pbcopy < ~/.ssh/id_rsa.pub
```

2. Open a browser and go to your repo at `https://github.com/username/reponame`


3. Click in the order of `Settings` -> `Deploy keys` -> `Add deploy key`


4. Paste contents of the public key. Add some text as `Title` (any text would do).

5. verify the key

```
$ ssh -T git@github.com

Hi username/reponame! You've successfully authenticated, but GitHub does not provide shell access.
```


### set git remote url

```
$ git remote -v


```

```
git remote set-url origin git@github.com:Wenliang-He/quantbook.git
```




$ ssh-keygen -t rsa -C "hwl@zjnu.edu.cn" -f "id_rsa_wen4edu"

```
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/Wen/.ssh/id_rsa): ~/.ssh/id_rsa_wen4edu
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in id_rsa_wen4edu.
Your public key has been saved in id_rsa_wen4edu.pub.
The key fingerprint is:
SHA256:y8/wUnJ5aQ5kZcgkDa9A0rW5YluQZ78aLBdPYLb1pyE hwl@zjnu.edu.cn
The key's randomart image is:
+---[RSA 2048]----+
|    ....+=..     |
|     o.. =+ o    |
|      + O oo     |
|       B Bo.     |
|      o SoE.o..  |
|     . *.==o++   |
|      o B+o=.    |
|       o.B  .    |
|        ..+      |
+----[SHA256]-----+
```

### References

- [Add Multiple Keys - freeCodeCamp](https://medium.freecodecamp.org/manage-multiple-github-accounts-the-ssh-way-2dadc30ccaca)
- [Add Multiple Keys - Stack Overflow](https://stackoverflow.com/questions/3860112/multiple-github-accounts-on-the-same-computer)
- [Use Key for the First Time](https://www.cnblogs.com/superGG1990/p/6844952.html)
- [Add Multiple Keys](https://www.jianshu.com/p/f2bef9737a8a)


