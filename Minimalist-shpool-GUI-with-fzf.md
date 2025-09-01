[@thiswillbeyourgithub](https://github.com/thiswillbeyourgithub/) [shared an example](https://github.com/shell-pool/shpool/issues/49) showing how to use [fzf](https://github.com/junegunn/fzf) as a minimalist shpool gui. Tested on zsh, the example below is triggered by the shortcut `ctrl+a followed by "w"` and allows to directly attach, create or kill sessions.

Note: fzf can be severly outdated in a lot of distributions.

```
# Shortcut:
#    ctrl+a then w to open the shpool session selector
#    ctrl+a then d to detach the current shpool session
#    ctrl+a then c to create a new shpool session
# keybindings:
#     k/x to kill
#     a/enter to attach
#     ctrl+r to reload list
shpool_choose() {
    if [ -z "$SHPOOL_SESSION_NAME" ]
    then
      cur_sess=""
      list_cmd="shpool list | tail -n +2 | cut -f1"
    else
      cur_sess=" (current: '$SHPOOL_SESSION_NAME')"
      list_cmd="shpool list | tail -n +2 | cut -f1 | \grep -v $SHPOOL_SESSION_NAME"
    fi
    cmd_output=$(
      eval "$list_cmd" | fzf \
          --bind "k:reload-sync(shpool kill {} ; $list_cmd)" \
          --bind "x:reload-sync(shpool kill {} ; $list_cmd)" \
          --bind "a:execute(shpool attach --force {})" \
          --bind "ctrl-r:reload-sync($list_cmd)" \
          --preview 'shpool list | grep {1}' \
          --bind "change:reload($list_cmd)" \
          --reverse \
          --height=~100% \
          --preview-window down:wrap \
          --header "Shpool sessions$cur_sess" \
          --no-select-1 \
          --no-info \
          --cycle \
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
alias shpool_create='shpool attach -f "$(date  +%m/%d_%H:%M:%S)"'
bindkey -s "^ac" 'shpool_create\n'
```