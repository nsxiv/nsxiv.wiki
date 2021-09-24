## Welcome to the nsxiv wiki!

For information on how to use nsxiv, please read the manpage.

    $ man nsxiv

For information on how to maintain your customization and configuration, follow
this [suckless guide](http://dwm.suckless.org/customisation/patches_in_git/).

- - -

## User scripts

Here are some examples scripts which add new and commonly requested functionality to nsxiv:

| Name | Comments |
| :--  | :--      |
| [nsxiv-env](https://github.com/nsxiv/nsxiv/wiki/nsxiv-env) | Pass arguments to nsxiv using environment variables. |
| [nsxiv-url](https://github.com/nsxiv/nsxiv/wiki/nsxiv-url) | Open remote files. |
| [nsxiv-rifle](https://github.com/nsxiv/nsxiv/wiki/nsxiv-rifle) | Open all images in a directory. |
| [nsxiv-saver](https://github.com/nsxiv/nsxiv/wiki/nsxiv-saver) | Use nsxiv as a xsecurelock screensaver |

## Tips and Tricks

These are a couple small one liner tips and tricks which you can incorporate into your personal scripts.

* Randomize images for slideshow

```sh
find . -type f | shuf | nsxiv -i -S 2
```

## Build scripts

Here are some examples scripts which change the behavior of compilation/linkage:

| Name | Comments |
| :--  | :--      |
| [override-config](https://github.com/nsxiv/nsxiv/wiki/override-config) | Make your config forwards compatible |
