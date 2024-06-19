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
    if [ -z "$SHPOOL_SESSION_NAME" ]
    then
        cur_sess=""
    else
        cur_sess=" (current: '$SHPOOL_SESSION_NAME')"
    fi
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
        --header "Shpool sessions$cur_sess" \
        --print-query \
        --no-select-1 \
        --no-exit-0
    ) || return
    # query is what is entered by the user, it's always present
    query=$(echo "$cmd_output" | head -n 1)
    # selection is the lines after query, that are only here if some sessions matched the query
    selection=$(echo "$cmd_output" | tail -n +2)
    if [ "$selection" ]
    then
        # notify-send "SEL $selection"
        shpool attach --force $selection
        return
    else
        # notify-send "NOSEL: $cmd_output"
        shpool attach --force $query
        return
    fi

}
bindkey -s "^aw" 'shpool_choose\n'
bindkey -s "^ad" 'shpool detach\n'
```