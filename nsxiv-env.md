The following script will run `nsxiv` using arguments extracted from the environment variables `NSXIV_ARGS_PRE` and `NSXIV_ARGS_POST`, and the CLI arguments passed to `nsxiv-env`.

The order of the arguments are as follows: `NSXIV_ARGS_PRE CLI_ARGS NSXIV_ARGS_POST`. If a `--` is detected in the CLI arguments, the arguments from NSXIV_ARGS_POST are put before it.

```sh
#!/usr/bin/env sh

preargs="${NSXIV_ARGS_PRE:-"-a -N nsxiv-env"}"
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