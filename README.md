# Intoxicated for OpenBSD

> **Experimental: it does not build yet.** There is nothing to play so far.

An OpenBSD port of [intoxicated](https://github.com/neoppix/intoxicated) by neoppix, which is itself a FreeBSD fork of [cordial](https://github.com/luohoa97/cordial) by luohoa97 and contributors. The goal is to run Roblox's Android x86-64 engine natively on OpenBSD.

## Status

- [x] CMake configures on OpenBSD
- [ ] First compatibility pass (`xlocale`, `sysctlbyname`, threads, `backtrace`, audio headers): written, not yet confirmed on OpenBSD
- [ ] `system_paths.cpp`, `freebsd_abi.c`, `freebsd_libc_compat.c` and `netdb_linux.cpp`
- [ ] Rust code
- [ ] Loading `libroblox.so` (W^X, `MAP_STACK`, BTCFI, TLS)
- [ ] Video (GLES3)
- [ ] Audio through `sndio` (no sound for now)

## Building (for development)

The build still fails. These steps are for anyone who wants to help with the port.

```sh
doas pkg_add git cmake rust
git clone --recursive https://github.com/SEU_USUARIO/intoxicated
cd intoxicated
git checkout openbsd-etapa1
ulimit -d $(ulimit -H -d)
cargo build -p intoxicated-runtime --release 2>&1 | tee build.log
```

Test environment: OpenBSD 8.0, amd64, Intel UHD 610.

## Contributing

Report OpenBSD-specific problems in this fork's issues. Include your system version (`uname -a`), your GPU and the part of `build.log` with the error.

## License and credits

GPL-3.0-or-later, the same as the original projects (see `LICENSE` and `THIRD-PARTY-NOTICES.md`). The runtime is the work of cordial, and the BSD groundwork comes from intoxicated. Roblox and its engine are the property of Roblox Corporation and are not distributed here.# Intoxicated for OpenBSD

> **Experimental: it does not build yet.** There is nothing to play so far.

An OpenBSD port of [intoxicated](https://github.com/neoppix/intoxicated) by neoppix, which is itself a FreeBSD fork of [cordial](https://github.com/luohoa97/cordial) by luohoa97 and contributors. The goal is to run Roblox's Android x86-64 engine natively on OpenBSD.

## Status

- [x] CMake configures on OpenBSD
- [ ] First compatibility pass (`xlocale`, `sysctlbyname`, threads, `backtrace`, audio headers): written, not yet confirmed on OpenBSD
- [ ] `system_paths.cpp`, `freebsd_abi.c`, `freebsd_libc_compat.c` and `netdb_linux.cpp`
- [ ] Rust code
- [ ] Loading `libroblox.so` (W^X, `MAP_STACK`, BTCFI, TLS)
- [ ] Video (GLES3)
- [ ] Audio through `sndio` (no sound for now)

## Building (for development)

The build still fails. These steps are for anyone who wants to help with the port.

```sh
doas pkg_add git cmake rust
git clone --recursive https://github.com/SEU_USUARIO/intoxicated
cd intoxicated
git checkout openbsd-etapa1
ulimit -d $(ulimit -H -d)
cargo build -p intoxicated-runtime --release 2>&1 | tee build.log
```

Test environment: OpenBSD 8.0, amd64, Intel UHD 610.

## Contributing

Report OpenBSD-specific problems in this fork's issues. Include your system version (`uname -a`), your GPU and the part of `build.log` with the error.

## License and credits

GPL-3.0-or-later, the same as the original projects (see `LICENSE` and `THIRD-PARTY-NOTICES.md`). The runtime is the work of cordial, and the BSD groundwork comes from intoxicated. Roblox and its engine are the property of Roblox Corporation and are not distributed here.# Intoxicated for OpenBSD

> **Experimental: it does not build yet.** There is nothing to play so far.

An OpenBSD port of [intoxicated](https://github.com/neoppix/intoxicated) by neoppix, which is itself a FreeBSD fork of [cordial](https://github.com/luohoa97/cordial) by luohoa97 and contributors. The goal is to run Roblox's Android x86-64 engine natively on OpenBSD.

## Status

- [x] CMake configures on OpenBSD
- [ ] First compatibility pass (`xlocale`, `sysctlbyname`, threads, `backtrace`, audio headers): written, not yet confirmed on OpenBSD
- [ ] `system_paths.cpp`, `freebsd_abi.c`, `freebsd_libc_compat.c` and `netdb_linux.cpp`
- [ ] Rust code
- [ ] Loading `libroblox.so` (W^X, `MAP_STACK`, BTCFI, TLS)
- [ ] Video (GLES3)
- [ ] Audio through `sndio` (no sound for now)

## Building (for development)

The build still fails. These steps are for anyone who wants to help with the port.

```sh
doas pkg_add git cmake rust
git clone --recursive https://github.com/SEU_USUARIO/intoxicated
cd intoxicated
git checkout openbsd-etapa1
ulimit -d $(ulimit -H -d)
cargo build -p intoxicated-runtime --release 2>&1 | tee build.log
```

Test environment: OpenBSD 8.0, amd64, Intel UHD 610.

## Contributing

Report OpenBSD-specific problems in this fork's issues. Include your system version (`uname -a`), your GPU and the part of `build.log` with the error.

## License and credits

GPL-3.0-or-later, the same as the original projects (see `LICENSE` and `THIRD-PARTY-NOTICES.md`). The runtime is the work of cordial, and the BSD groundwork comes from intoxicated. Roblox and its engine are the property of Roblox Corporation and are not distributed here.
