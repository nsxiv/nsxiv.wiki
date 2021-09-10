This script will take care of opening remote files.

```sh
#!/usr/bin/env sh

cache_dir="/tmp/nsxiv"

get_image(){
    [ -d "$cache_dir" ] || mkdir -p -- "$cache_dir" || exit 1
    for i in "$@"; do
        name=${i##*/}
        curl -sL "$i" > "$cache_dir/$name" &&
            files="$files $cache_dir/$name"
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
                "-S"|"-s"|"-z") args="$args $1 $2"; shift;;
                *) args="${args} $1";;
            esac
            ;;
        *http*://*.*) urls="${urls} $1" ;;
        *) printf "error no url nor option\n" > /dev/stderr; exit 1;;
    esac
    shift
done

[ -z "$urls" ] && exit 1
get_image $urls && nsxiv $args "$cache_dir"
```
