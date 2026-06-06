# customScripts
here are custom scripts that i usually use...

### pbcopy and pbpaste  for linux

```
sudo apt install xclip -y

cat << EOF >> ~/.zshrc

alias pbcopy='xclip -selection clipboard'
alias pbpaste='xclip -selection clipboard -o'
EOF
source ~/.zshrc
```
