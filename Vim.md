## Books
- [vim galore](https://github.com/mhinz/vim-galore)
- [why vim](http://www.viemu.com/a-why-vi-vim.html)

## Plugins
- [tpope/vim-surround](https://github.com/tpope/vim-surround) - highlight parent brackets
- [gcmt/breeze](https://github.com/gcmt/breeze.vim) - something with html jumping
- [shougo/unite](https://github.com/Shougo/unite.vim) like ctrlp but with settings
- [klen/python-mode](https://github.com/klen/python-mode) python for vim
- [scrooloose/syntastic](https://github.com/scrooloose/syntastic) syntax checking for vim
- [tpope/vim-fugitive](https://github.com/tpope/vim-fugitive) git for vim (?)
- [nvie/vim-flake8]() flake8 for vim
- [tpope/vim-surround](https://github.com/tpope/vim-surround) ci" on steroids


***
[carlhuda/janus](https://github.com/carlhuda/janus) Supercharged vim

## Keybinds
- `:so ~/.vimrc` reload config without exiting vim
- `gu` convert to small caps
- `}` move to end of paragraph, `{` move to start of a paragraph
- `>` increase indent
- `~` swap case (on this letter)
- `:sv <filename>` split layout vertically
- `:vs <filename>` split layout horisontally
- `:ls` list items in buffer
- `%` jump to the matching bracket
- `fo` jump to next occurance of o character
- `30i-<esc>` print 30 times -
- `*` find next occurance of word, `#` find prev occurance of word
- `i` incert mode in current position, `I` insert mode from start of string, `A` insert mode at end of string
- `shift + r` switch to replace mode
- `ctrl + ww` switch to the next split
- `c2w` delete and insert
- `inoremap jj <Esc>` or better nnoremap capsloc to be escape
- `q/` list of recent searches, olso `@` might help either



## .vimrc
Recommended settings for syntatyc from syntatic

    set statusline+=%#warningmsg#
    set statusline+=%{SyntasticStatuslineFlag()}
    set statusline+=%*
    
    let g:syntastic_always_populate_loc_list = 1
    let g:syntastic_auto_loc_list = 1
    let g:syntastic_check_on_open = 1
    let g:syntastic_check_on_wq = 0

specify areas for new file

    set splitbelow
    set splitright

remap keys to switch between split screen in one keystroke

    "split navigations
    nnoremap <C-J> <C-W><C-J>
    nnoremap <C-K> <C-W><C-K>
    nnoremap <C-L> <C-W><C-L>
    nnoremap <C-H> <C-W><C-H>

mark extraspaces as red `au BufRead,BufNewFile *.py,*.pyw,*.c,*.h match BadWhitespace /\s\+$/`

