# 우분투 설치후 하는 작업

## 패키지 설치
* basic packages
```
sudo apt-get install vim terminator make build-essential filezilla
```
* tlp, tlp-rdw
* playonlinux
* zsh
  * https://github.com/robbyrussell/oh-my-zsh/wiki/Themes
  * https://wayhome25.github.io/etc/2017/03/12/zsh-alias/
```
sudo apt-get install zsh zsh-syntax-highlighting
sudo apt-get install fonts-powerline
```

## zsh 세부설정
* 테마 설정
> ZSH_THEME="agnoster" in .zshrc

* 사용자 이름 안보이게 하기
```sh
prompt_context() {
  if [[ "$USER" != "$DEFAULT_USER" || -n "$SSH_CLIENT" ]]; then
    prompt_segment black default "%(!.%{%F{yellow}%}.)"
  fi
}
```