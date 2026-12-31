

Welcome to Kubernetes study.

Book Extracts:
List of [[Manning book extracts]]

The hardest first step is getting the Obsidian Note taking and storing app working.

Like all open source, that is the money that went into proper and corrrect documentation.

- Install [[Obsidian]]
- Integrate with [[Claude AI]]
- Finish [[Docker]] refresher
- Install [[Homebrew]]
- Get [[Linux]] as base. Study [[Bash]] for general programming
- Install [[Kubernetes]]
	- Rancher Desktop https://rancherdesktop.io/
		- Tmux: `brew install tmux`
		- Vim or nvim: Vim zit al in MacOS
		- kubectl: brew install kubectl
		- k9s: brew install k9s
- Understand [[AI Agents]]
- Follow [[CubeKraft]]
- 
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
    