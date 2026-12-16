set encoding=UTF-8
" set line numbers
set number
" set relative numbers
set rnu
" avoid hidden characters
set nolist
 "turn on syntax highlighting
syntax on
" automatically wrap text that extends beyond the screen length
set wrap
" enable mouse usage
set mouse=a
" make Vim behave in a more useful way
set nocompatible
" define number of colors
set t_Co=256
" define initial background (light/dark)
set background=dark
" always display status line
set laststatus=2
" do not show mode
set noshowmode
" highlight search matches
set hlsearch
" searches are case insensitive
set ignorecase
" ...unless they contain at least one capital letter
set smartcase

" Automatic installation of vim-plug (https://github.com/junegunn/vim-plug)
if empty(glob('~/.vim/autoload/plug.vim'))
	silent !curl -fLo ~/.vim/autoload/plug.vim --create-dirs
        \ https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
    autocmd VimEnter * PlugInstall --sync | source $MYVIMRC
endif

" Keep Plug commands between plug#begin() and plug#end().
call plug#begin('~/.vim/bundle')

" PLUGINS
" syntax
Plug 'sheerun/vim-polyglot'                            " syntax highlight for most popular languages
" status bar
Plug 'itchyny/lightline.vim'                           " lightline support
Plug 'maximbaz/lightline-ale'                          " lightline theme
" themes
Plug 'morhetz/gruvbox'
Plug 'shinchu/lightline-gruvbox.vim'
" typing
Plug 'jiangmiao/auto-pairs'
Plug 'tpope/vim-surround'                              " surround support

Plug 'airblade/vim-gitgutter'                          " gitgutter support
Plug 'preservim/nerdtree'                              " file hierarchy support
Plug 'ryanoasis/vim-devicons'                          " file hierarchy icons support
" IDE
Plug 'junegunn/fzf'                                    " fzf native plugin
Plug 'junegunn/fzf.vim'                                " fzf.vim
Plug 'easymotion/vim-easymotion'                       " search terms within a file (<leader><leader> + s/b/f)
Plug 'mhinz/vim-signify'                               " shows all VCS modifications
Plug 'yggdroot/indentline'                             " vertical line for indented blocks
Plug 'scrooloose/nerdcommenter'                        " comment/uncomment line (space + space)

" All of your Plugins must be added before the following line
call plug#end()              " required
filetype plugin indent on    " required

" color scheme and contrast mode
colorscheme gruvbox
"let g:gruvbox_contrast_dark = "hard"

" MAPPINGS
" nerdtree shortcuts
let mapleader = ","
noremap <leader>m :NERDTreeToggle<CR>
noremap <leader>n :NERDTreeFocus<CR>
" nerdcommenter shortcuts
let g:NERDCreateDefaultMappings = 0
nmap <Space><Space> <Plug>NERDCommenterToggle
xmap <Space><Space> <Plug>NERDCommenterToggle
" fzf
nnoremap <leader>f :Files<CR>
"" Smart window switching (works everywhere)
noremap <C-h> <C-W>h
noremap <C-j> <C-W>j
noremap <C-k> <C-W>k
noremap <C-l> <C-W>l
" Resize Vim windows
nnoremap <leader>> 10<C-w>>
nnoremap <leader>< 10<C-w><
