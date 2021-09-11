This script will take care of opening remote files.

```sh
#!/usr/bin/env sh

cache_dir="/tmp/nsxiv"

get_image() {
    [ -d "$cache_dir" ] || mkdir -p -- "$cache_dir" || exit 1
    for i in "$@"; do
        curl -sL "$i" > "$cache_dir/${i##*/}"
    done
}

cleanup() {
    rm -f -- "$cache_dir"/*
}

trap cleanup EXIT
while [ -n "$1" ]; do
    case "$1" in
        -*)
            case "$1" in 
                "-A"|"-e"|"-G"|"-g"|"-N"|"-n"|\
                "-S"|"-s"|"-z") args="$args $1 $2"; shift ;;
                *) args="$args $1" ;;
            esac
            ;;
        *http*://*.*) urls="$urls $1" ;;
        *) echo "error no url nor option" >&2; exit 1 ;;
    esac
    shift
done

[ -n "$urls" ] && get_image $urls
[ "$(find "$cache_dir" -type f -print | wc -l)" -ne 0 ] &&
    nsxiv $args "$cache_dir"
```
