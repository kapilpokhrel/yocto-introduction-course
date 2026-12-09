## Toolchain: aarch64-linux-gnu toolchain

compiler: aarch64-linux-gnu-gcc
readelf: aarch64-linux-gnu-readelf

## Build command

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

## Runnnig 

`make` will automatically run the build too (added for buildlog)

To run it again, you can do

```bash
make run
```

It sets the library path to the current directory with `LD_LIBRARY_PATH=.` and runs
`./hello`

