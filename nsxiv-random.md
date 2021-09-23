The following script will run `nsxiv` randomizing the input files. If you pass some folder, it will randomize its inner images as well.

```sh
#!/usr/bin/env sh

list_img () {
    find -L "$1" -maxdepth 1 -type f -print |
      grep -iE '\.(jpe?g|png|gif|webp|tiff|bmp)$' |
      xargs echo
}

is_img () {
    case "${1##*.}" in
        "jpg"|"jpeg"|"png"|"gif"|"webp"|"tiff"|"bmp") return 0 ;;
        *) return 1 ;;
    esac
}

### main ###

while getopts A:abce:fG:g:hin:N:opqrS:s:T:tvZz:0 opt; do
    case "$opt" in
        [a-z]|[A-Z]) args="$args -$opt $OPTARG" ;;
        *) die ;;
    esac
done
shift "$((OPTIND-1))"
[ -z "$1" ] && die "No arguments given"

images=""
while [ -n "$1" ]; do
    if is_img "$1"; then    
        images="$images $1"
    else
        images="$images $(list_img "$1")"
    fi
    shift
done

images="$(printf "%s" "$images" | tr ' ' '\n' | shuf | tr '\n' ' ')"

nsxiv $args $images

```