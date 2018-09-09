# 우분투 설치후 하는 작업

## Basic Package
```
sudo apt-get install vim terminator make build-essential filezilla
sudo apt-get install tlp tlp-rdw
sudo apt-get install playonlinux
sudo apt-get install git gitk cmake cppcheck cppcheck-gui doxygen doxygen-gui graphviz checkinstall findbugs checkstyle
sudo apt-get install filezilla
sudo apt-get install kazam
sudo apt-get install htop
sudo apt-get install clang-6.0 clang-tidy-6.0 clang-format-6.0
```

## Zsh
* zsh install
  * https://github.com/robbyrussell/oh-my-zsh/wiki/Themes
  * https://wayhome25.github.io/etc/2017/03/12/zsh-alias/
```
sudo apt-get install zsh zsh-syntax-highlighting
sudo apt-get install fonts-powerline
```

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
* Font 설치(https://github.com/powerline/fonts)
## Acrobat PDF Reader
* https://linuxconfig.org/how-to-install-adobe-acrobat-reader-on-ubuntu-18-04-bionic-beaver-linux
```
wget ftp://ftp.adobe.com/pub/adobe/reader/unix/9.x/9.5.5/enu/AdbeRdr9.5.5-1_i386linux_enu.deb
sudo gdebi AdbeRdr9.5.5-1_i386linux_enu.deb
```
## HWP Viewer
* https://www.hancom.com/cs_center/csDownload.do

## Android 개발환경 설정
* android studio 설치
* JDK 설치(https://linuxconfig.org/how-to-install-java-on-ubuntu-18-04-bionic-beaver-linux)

## Dropbox
* https://www.linuxbabe.com/ubuntu/install-dropbox-ubuntu-18-04