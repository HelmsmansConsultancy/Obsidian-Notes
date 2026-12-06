Welcome to Kubernetes study.

The hardest first step is getting the Obsidian Note taking and storing app working.

Like all open source, that is the money that went into proper and corrrect documentation.

 - Install Obsidian
	 - Go to https://obsidian.md/download
	 - Go to https://apps.apple.com/us/app/obsidian-connected-notes/id1557175442
 - Enable community plugins in Obsidian:
    - Go to _Vault's setup_ → _Community plugins_ 
    - Toggle "Turn on community plugins" 
    - => Obsidian Preferences => Plugins => Enable plugins
- Install the Git plugin by Vinzent:
    - Navigate to _Browse_ → search for "Git"
    - Install and enable the plugin
    - => search for Vinzent Git => install
- Docker
	- Finish Docker refresher https://www.udemy.com/course/docker-kubernetes-the-practical-guide/
	- Get into AI meeting
	- Udemy 
- Install Homebrew
	- Script: /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
	- PKG package install https://github.com/Homebrew/brew/releases/tag/7.0.19
	- Which shell are you using? echo $0 
		zsh / bash / sh
		zsh: ~/.zprofile 
- Get Linux as base
	- Using vim
	- Udemy https://www.udemy.com/course/lpic-1-linux-administrator-101-500/
- Install [[Kubernetes]]
	- Rancher Desktop https://rancherdesktop.io/
		- Tmux: `brew install tmux`
		- Vim or nvim: Vim zit al in MacOS
		- kubectl: brew install kubectl
		- k9s: brew install k9s
	```
" Ensure Vim uses filetype plugins
filetype plugin on

" Enable indentation
filetype indent on

" Set the default indentation to 2 spaces for all files
set tabstop=2
set softtabstop=2
set shiftwidth=2
set expandtab

" Highlight trailing whitespace in all files
autocmd BufRead,BufNewFile * match Error /\s\+$/

" Enable auto-indentation
set autoindent

" Turn on syntax highlighting
syntax on

" Set backspace so it acts more intuitively
set backspace=indent,eol,start
```
		- kubectl
	```
alias k='kubectl'
source /etc/bash_completion # not needed on macos
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
```
		- k9s
	- Udemy https://www.udemy.com/course/kubernetes-masterclass-for-beginners/
- Study [[AI]]
	- etc...
    