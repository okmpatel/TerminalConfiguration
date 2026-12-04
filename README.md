# Terminal Setup 

## Alias

Add alias to `.bashrc` file

```
# command used to opeon codium
alias codium='flatpak run com.vscodium.codium'

# command used to refreshes package lists
alias update='sudo apt update'

# command used to upgrades installed packages
alias upgrade='sudo apt upgrade'

# command used to upgrades packages and can remove packages if necessary
alias fullupgrade='sudo apt full-upgrade'

# command used to removes unnecessary dependencies
alias autoremove='sudo apt autoremove'
```
