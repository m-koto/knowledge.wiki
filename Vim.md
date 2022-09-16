```
set title
set number
set ruler
set wildmenu

set clipboard+=unnamed

set ignorecase

set whichwrap=b,s,h,l,<,>,[,]

set nobackup
"set noswapfile

set backspace=indent,eol,start
set ambiwidth=double

set expandtab
set tabstop=2
set shiftwidth=2
set autoindent

colorscheme evening

" remap
inoremap jj <Esc>
nnoremap n nzz
nnoremap N Nzz
nnoremap * *zz
nnoremap # #zz
nnoremap g* g*zz
nnoremap g# g#zz
nnoremap + <C-a>
nnoremap - <C-x>
nnoremap <space>. :<c-u>tabedit $MYVIMRCM<CR>

```

```
Plugin 'VundleVim/Vundle.vim'
Plugin 'tyru/open-browser.vim'
Plugin 'scrooloose/nerdtree'
Plugin 'git://github.com/tpope/vim-fugitive.git'
Plugin 'godlygeek/tabular'
Plugin 'plasticboy/vim-markdown'
Plugin 'morhetz/gruvbox'
```