### :heavy_check_mark: EXIBIR GIT BRANCH ATUAL NO TERMINAL LINUX

```BASH
nano ~/.bashrc
```

No final do arquivo insira as seguintes linhas.

```BASH
# Git branch in prompt.
parse_git_branch() {
    git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
export PS1="\u@\h \W\[\033[32m\]\$(parse_git_branch)\[\033[00m\] $ "
```
