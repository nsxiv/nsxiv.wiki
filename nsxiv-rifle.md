This is a modified and more performant version of the
[sxiv-rifle](https://github.com/ranger/ranger/blob/master/examples/rifle_sxiv.sh) script.
This script opens an image as well as all the other images in that directory.

```sh
#!/bin/sh

tmp="/tmp/nsxiv_rifle_$$"

listfiles () {
    find -L "///${1%/*}" -maxdepth 1 -type f \
      \( -iname '*.jpg' -o -iname '*.jpeg' -o -iname '*.png' -o -iname '*.gif' \
      -o -iname '*.webp' -o -iname '*.tiff' -o -iname '*.bmp' \) -print |
      sort | tee "$tmp"
}

is_img () {
    case "${1##*.}" in
        "jpg"|"jpeg"|"png"|"gif"|"webp"|"tiff"|"bmp") return 0 ;;
        *) return 1 ;;
    esac
}

open_img () {
    is_img "$1" || exit 1
    trap 'rm -f $tmp' EXIT
    count="$(listfiles "$1" | grep -nF "$1")"
    if [ -n "$count" ]; then
        nsxiv -i -n "${count%%:*}" -- < "$tmp"
    else
        nsxiv -- "$@" # fallback
    fi
}

while getopts abcfhiopqrtvZA:e:G:g:N:S:s:z: opt; do
    case "$opt" in
        [a-z]|[A-Z]) args="$args -$opt $OPTARG" ;;
        *) exit 1 ;;
    esac
done
shift "$((OPTIND-1))"
[ "$1" = '--' ] && shift

case "$1" in
    "") echo "Usage: ${0##*/} PICTURES" >&2; exit 1 ;;
    /*) open_img "$1" ;;
    "~"/*) open_img "$HOME/${1#"~"/}" ;;
    *) open_img "$PWD/$1" ;;
esac
```

One thing to note here is that `-maxdepth` is not posix, so it may not be available
on your version of `find` if you're on a non-GNU system. Please make the following
changes if `-maxdepth` is not available for you. This may cause slight performance
decrease.

```diff
-    find -L "///${1%/*}" -maxdepth 1 -type f \
+    find -L "///${1%/*}" \( ! -path "///${1%/*}" -prune \) -type f \
```

While `-iname` is not posix either, it is quite portable.