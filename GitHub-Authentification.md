
Assume you are in a local git repository. Two configuration files exist: one local, one global.
```
$ cat .git/config   # local
$ cat ~/.gitconfig  # global
```
To change it, use `git config`. The `--global` option decides whether to change the configuration globally or locally. 

## Method 1: Using Credential Caching

- For **Windows**, use

```
$ git config --global credential.helper store
$ git push https://github.com/username/reponame.git
Username: <type your username>
Password: <type your password>
```
The downside of this method is that the your password will be stored completely unencrypted at `~/.git-credentials`. 

To undo it, you can use
```
git config --unset credential.helper
```

- For **Windows**, other than `store`, you can also use `wincred` or `manager` (during Git installation, you must click `Enable Git Credential Manager`). 

```
$ git config --global credential.helper winstore
```
or
```
$ git config --global credential.helper manager
```

- For Git 1.7.9+ on **OSX**, use

```
$ git config --global credential.helper osxkeychain
```

- For Git 2.11+ on **OSX**, use

```
$ git config --global credential.helper libsecret
```

- For Git 1.79+ on **Linux**, you can cache the credential in memory. The password will not touch the disk. 

```
$ git config credential.helper cache
```
You can also specify a cache expiration time.
```
$ git config credential.helper "cache --timeout 7200"
```
After enabling credential caching, it will be cached for 7200 seconds (or 2 hours). 

## Method 2: Editing Local Configuration File

Go to your local repository and check the `.git/config` file.

```
$ cat .git/config
```

Another way to check local configuration is to use `git config`. 
```
$ git config remote.origin.url
https://github.com/username/reponame.git
```
This method does not mind the path you are at but can only check specific information one at a time. 


To edit the file, you can edit it directly using a text editor. 
```
$ nano .git/config
```

This file contains a section called `remote` with an entry called `url`. Prefix the host `url` with your username. 
```
url = https://username@repo-url.com
```

You can also add the password. 
```
url = https://username:password@repo-url.com
```

Alternatively, we can use `git config`. 
```
$ git config remote.origin.url "https://username:password@repo-url.com"
```

## Method 3: Using SSH Keys


```
$ git config remote.origin.url
https://github.com/username/reponame.git
```

Change `https://github.com/` to `git@github.com:` as follows.
```
$ git config remote.origin.url "git@github.com:username/reponame.git"
```

Alternatively, we can directly edit the configuration file under the local `.git` folder.
```
nano .git/config
```

## References

- [Stack Overflow - post1](https://stackoverflow.com/questions/5343068/is-there-a-way-to-skip-password-typing-when-using-https-on-github)
- [Stack Overflow - post2](https://stackoverflow.com/questions/11693074/git-credential-cache-is-not-a-git-command)
- [Bitbucket Support](https://confluence.atlassian.com/bitbucketserver/permanently-authenticating-with-git-repositories-776639846.html)

