The following script will run `nsxiv` using arguments extracted from the environment variables `NSXIV_OPTS`. CLI arguments takes priority over `NSXIV_OPTS`.

You can edit `NSXIV_OPTS` in the script or export NSXIV_OPTS in your shell profile (e.g `~/.bash_profile` or `~/.zprofile`) to change the default arguments passed to nsxiv.

```sh
#!/usr/bin/env sh

NSXIV_OPTS="${NSXIV_OPTS:-"-a -q"}"
# set default args here    ^   ^  inside the quotes

while getopts abcfhiopqrtvZ0A:e:G:g:N:n:S:s:T:z: opt; do
  case $opt in
    [a-z]|[A-Z]) NSXIV_OPTS="$NSXIV_OPTS -$opt $OPTARG" ;;
    *) exit 1 ;;
  esac
done
shift "$((OPTIND-1))"

nsxiv $NSXIV_OPTS -- "$@"
```

One thing to note is that if you rename this script to `nsxiv` and put in in your `PATH` before `nsxiv` (the actual binary) you will have to use the entire path to call `nsxiv`, otherwise the script will go into an infinite recursion.

```diff
-nsxiv $NSXIV_OPTS -- "$@"
+/path/to/nsxiv $NSXIV_OPTS -- "$@"
```