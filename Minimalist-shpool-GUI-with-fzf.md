[@thiswillbeyourgithub](https://github.com/thiswillbeyourgithub/) [shared an example](https://github.com/shell-pool/shpool/issues/49) showing how to use [fzf](https://github.com/junegunn/fzf) as a minimalist shpool gui. Tested on zsh, the example below is triggered by the shortcut `ctrl+a followed by "w"` and allows to directly attach, create or kill sessions. Note: fzf can be severly outdated in a lot of distributions.

```
# shpool session selector
# Shortcut:
#    ctrl+a then w to open the shpool session selector
#    ctrl+a then d to detach the current shpool session
# keybindings:
#     k/x to kill
#     a/enter to attach
#     ctrl+r to reload list
shpool_choose() {
    list=$(shpool list | tail -n +2)
    cmd_output=$(
    shpool list | tail -n +2 | cut -f1 | fzf \
        --bind 'k:reload-sync(shpool kill {} ; shpool list | tail -n +2 | cut -f1)' \
        --bind 'x:reload-sync(shpool kill {} ; shpool list | tail -n +2 | cut -f1)' \
        --bind 'a:execute(shpool attach --force {})' \
        --bind 'ctrl-r:reload-sync(shpool list | tail -n +2 | cut -f1 )' \
        --preview 'shpool list | tail -n +2 | sed -n "$(({n}+1))"p' \
        --bind "change:reload(shpool list | tail -n +2 | cut -f1)" \
        --reverse \
        --height=~100% \
        --preview-window down:wrap \
        --header "Shpool sessions" \
        --print-query \
        --no-select-1 \
        --no-exit-0
    ) || return

    # notify-send "$cmd_output"
    [ -n "$cmd_output" ] && shpool attach --force $cmd_output
}
bindkey -s "^aw" 'shpool_choose\n'
bindkey -s "^ad" 'shpool detach\n'
```