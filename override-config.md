This change will make your config forwards compatible with all new config
options. Without this any additional config option will cause you to need to
update your config.h to include new options.

Steps:

1. If you have a config.h rename it to config.c. You can and should remove any
   options you don't want to explicitly override
2. Generate a clean config.h (`make config.h`)
3. Run `sed -i "s/^static //g; s/ = / __attribute__((weak))&/g" config.h && sed -i "s/OBJS =/OBJS +=/g" Makefile`
4. Now run `OBJS=config.o make`

Any config option defined in config.c will override the defaults and if an
option is not specified, the default will be used. Any time you want to update
to the latest version, simply delete config.h and repeat steps 2-4
