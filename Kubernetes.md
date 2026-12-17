
Kubernetes concepts:
- Pods
- Services
- Worker / Master Nodes
- [[kubectl]]
- 

Kubernetes books
- [[Manning Kubernetes in Action 2nd]]
- 

https://www.udemy.com/course/docker-mastery/learn/lecture/38001224?start=0#overview

Install Kubernetes: 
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
    

ECS vs EKS
![[Screenshot 2026-12-07 at 22.39.55.png]]



