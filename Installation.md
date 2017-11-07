debian:

* apt install build-essential git libssl-dev libpcre-dev
* make

arch:

Arch has two versions of OpenSSL. It is necessary to pass arguments to the compiler and linker such that OpenSSL-1.0 is used.

* Add `-I/usr/include/openssl-1.0` to `CFLAGS`
* Add `-L/usr/lib/openssl-1.0` to `LIBS`