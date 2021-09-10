The following script will run `nsxiv` using arguments extracted from the environment variables `NSXIV_ARGS_PRE` and `NSXIV_ARGS_POST`, and the CLI arguments passed to `nsxiv-env`.

The order of the arguments are as follows: `NSXIV_ARGS_PRE CLI_ARGS NSXIV_ARGS_POST`. If a `--` is detected in the CLI arguments, the arguments from NSXIV_ARGS_POST are put before it.

You can edit `defargs` in the script or export NSXIV_ARGS_PRE in your shell profile to change the default arguments passed to nsxiv.

```sh
#!/usr/bin/env sh

defargs="-a -N nsxiv-env"
preargs="${NSXIV_ARGS_PRE:-"$defargs"}"
postargs="$NSXIV_ARGS_POST"

{
    printf "%s\0" $preargs
    for i; do
        if [ "$i" != "--" ]; then
            printf "%s\0" "$i"
        else
            printf "%s\0" $postargs --
        fi
    done
} | exec xargs -0 nsxiv
```