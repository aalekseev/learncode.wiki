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

