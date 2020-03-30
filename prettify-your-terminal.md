## .bash_profile or .bashrc

`.bash_profile` is executed for login shells (configuration setup upon console login like remotely _ssh_ing) and `.bashrc` for interactive non-login shells (opening up terminal after logged in). Add script below to your `.bash_profile` to source `.bashrc` and setup your shell configurations in `.bashrc`.

```
if [ -f ~/.bashrc ]; then
  source ~/.bashrc
fi  
```


## References:
[.bash_profile vs .bashrc](https://medium.com/@abhinavkorpal/bash-profile-vs-bashrc-c52534a787d3) - excellent breakdown of difference between `.bash_profile`, `bashrc`, as well as `.profile`.
[About bash_profile and bashrc on macOS](https://scriptingosx.com/2017/04/about-bash_profile-and-bashrc-on-macos/)