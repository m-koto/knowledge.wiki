```
set encoding=utf-8
scriptencoding utf-8

"set autoread


set title
set number
set ruler
set wildmenu
set ambiwidth=double

set scrolloff=8

set clipboard+=unnamed
set whichwrap=b,s,h,l,<,>,[,] "~を含めたほうがいい?
set backspace=indent,eol,start

set nobackup
"set noswapfile

set expandtab
set tabstop=2
set shiftwidth=2
set autoindent

colorscheme evening

set ignorecase
set hlsearch
set incsearch

" remap
" nmap...normalMode
" imap...insertMode
" xmap...visualMode
" nnoremap...再マップを抑制


nmap <Esc><Esc> :nohlsearch<CR><Esc>

inoremap jj <Esc>
"inoremap <silent> jj <ESC>:<C-u>w<CR>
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