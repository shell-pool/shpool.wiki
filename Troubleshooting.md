## `shpool attach` hangs when trying to launch a new shell

Make sure that your default shell arrives at a normal shell prompt when launched. In order to set up a prompt prefix, shpool expects that your shell will behave as an interactive shell when it first launches. If you have something in your startup .rc file that pauses setup for some sort of non-shell interaction, this expectation is violated. Examples might include having a `sudo` command in your `.bashrc` or having a `read` loop that asks you to choose between one of several workspaces to focus on.

See [#66](https://github.com/shell-pool/shpool/issues/66) for more context. Once that issue is closed, you will be able to have interaction in your startup config by disabling the prompt with `prompt_prefix = ""`.

## neovim does not resize properly after reattach

Certain terminals support in-band resize events, and when neovim detects that such a terminal is attached, it will switch from listening for SIGWINCH events, which shpool generates to indicate size change to only paying attention to these in-band resizes. shpool does not know how to generate in-band resizes, so neovim will not know that it needs to redraw when the terminal reattaches with a new size.

As a workaround, you can run

```
:lua io.stdout:write('\027[?2048h')
```

from within neovim after the reattach.

See #240 for updates on the status of this issue.

## prompt prefix does not appear in nu shell

Shpool does not support injecting prompts into nu shell. Prior to #272 being merged and released, this manifests as shpool hanging while trying to spawn a nu shell. After that fix, shpool will work with nu, but will not inject a prompt prefix even if you configure one. Either way, shpool will work with nu when `prompt_prefix = ""`.