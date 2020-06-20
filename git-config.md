Because I can't figure out how to make SSH work, *yet*, configuring *Git* to store credentials: 

```bash
$ git config --global credential.helper cache
```

Optional parameter of setting timeout if you want to enter your credentials after sessions timeout after say 5 hours, for extra security.

```bash
$ git config --global credential.helper 'cache --timeout=1800' # 1800 seconds = 5 hours (360 seconds = 1 hour)
```

for **Windows**: 

```bash
$ git config --global credential.helper wincred
```

---

References
---

- [Caching your GitHub password in Git](https://help.github.com/articles/caching-your-github-password-in-git)
- [_git config_ | Atlassian Git tutorial](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-config)