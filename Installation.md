debian:

* apt install build-essential git libssl-dev libpcre-dev
* make

arch:

Arch currently has two versions of OpenSSL: 1.0 and 1.1. The compilation will fail as vanitygen expects version 1.0 but 1.1 will be picked up by default.

It is necessary to pass arguments to the compiler and linker such that OpenSSL-1.0 is used.

* Add `-I/usr/include/openssl-1.0` to `CFLAGS`
* Add `-L/usr/lib/openssl-1.0` to `LIBS`