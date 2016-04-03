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

***
[carlhuda/janus](https://github.com/carlhuda/janus) Supercharged vim

## Keybinds
- `:so ~/.vimrc` reload config without exiting vim
- `gu` convert to small caps
- `}` move to end of paragraph
- `>` increase indent
- `~` swap case (on this letter)

## .vimrc
Recommended settings for syntatyc from syntatic

    set statusline+=%#warningmsg#
    set statusline+=%{SyntasticStatuslineFlag()}
    set statusline+=%*
    
    let g:syntastic_always_populate_loc_list = 1
    let g:syntastic_auto_loc_list = 1
    let g:syntastic_check_on_open = 1
    let g:syntastic_check_on_wq = 0

