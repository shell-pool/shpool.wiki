As of [PR#223](https://github.com/shell-pool/shpool/pull/223), shpool will land all the env vars listed in the `forward_env` config variable to `$SHPOOL_SESSION_DIR/forward.env` in `VAR=value` ini style.

This means that if you want to always have fresh forwarded environment variables, you can implement a hook to read the .env file and then invoke that hook in your shell after you reattach.

In bash, this hook is as simple as

```
source $SHPOOL_SESSION_DIR/forward.env
```