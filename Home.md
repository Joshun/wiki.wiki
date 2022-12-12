Miscellaneous notes for things I would otherwise forget

# Cross-compiling Rust projects for OpenWRT

1. Add this to PATH:
```
/home/josh/build/openwrt-ng/staging_dir/toolchain-mipsel_24kc_gcc-8.4.0_musl/bin/:
```
(replace `/home/josh/build/openwrt-ng` with OpenWRT source location; must be built first)

2. Add following to `.cargo/config`
```
[target.mipsel-unknown-linux-musl]
linker = "mipsel-openwrt-linux-gcc"
ar = "mipsel-openwrt-linux-ar"
```

3. Build project with
```
cargo build --target=mipsel-unknown-linux-musl
```
(`--release` for optimized build)

# Directory usage (using only basic utils)
```
du -h --max-depth 5  | sort -h
```