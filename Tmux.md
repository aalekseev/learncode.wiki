## Resources
- [Tmux copy paste on OsX](https://robots.thoughtbot.com/tmux-copy-paste-on-os-x-a-better-future)
- [Tmux shortcuts from Ali](https://gist.github.com/MohamedAlaa/2961058)

## Keybindings
- `C-b "` split horisontally
- `C-b %` split vertically
- `C-b d` end session
- `tmux kill-session -t 0` kill session #0
- `C-b <arrow>` select window
- `C-b w` list of windows
- `C-b ?` list of all hotkeys
- `C-b z` fullscreen pane
- `C-b c` add new window
- `C-b <window number>` jump to window
- `tmux attach -t 0` attach to seesion
- `C-b ,` rename current window
- `C-b { or }` swap pane
- `tmux source-file ~/.tmux.conf` reload conf file
- `tmux new -s airbrake && tmux attach -t airbrake` name session and attach to it
- `C-b x` kill window


## Tmuxinator
`tmuxinator new proj` create a new proj.yml file and jump to it with vim
`tmuxinator start [project] [params]` start new tmuxinator session with params or without

### custom layout
`tmux list-windows`
`layout: bb62,159x48,0,0{79x48,0,0,79x48,80,0}`

### pass args to project
    # ~/.tmuxinator/project.yml
    
    name: project
    root: ~/<%= @args[0] %>

## .tmux.conf
switch between windows(panes?) with vim keys

    set-window-option -g mode-keys vi
    bind h select-pane -L
    bind j select-pane -D
    bind k select-pane -U
    bind l select-pane -R

thoughtrobot .file

    # improve colors
    set -g default-terminal "screen-256color"
    
    # soften status bar color from harsh green to light gray
    set -g status-bg '#666666'
    set -g status-fg '#aaaaaa'
    
    # remove administrative debris (session name, hostname, time) in status bar
    set -g status-left ''
    set -g status-right ''

## Tmuxp
`pip install tmuxp`

`tmuxp load .`

## Links
- [About tmux](http://tmuxp.readthedocs.org/en/latest/about_tmux.html)
- [Tmux cheatsheet](https://gist.github.com/MohamedAlaa/2961058)
