## Cross Compile Platform
Debian _Stretch_ gcc comes with an arm cross compiler. With Debian _Jessie_ [Cross Toolchain](https://wiki.debian.org/CrossToolchains#For_jessie_.28Debian_8.29) must be installed.
Basically there's another third way based on [KYTV](http://killyourtv.i2p.xyz/howtos/sbuild+btrfs+schroot/) see Tails Build Environment - Build Packages. Unfortunately, kytv's pages aren't reachable due to <https://twitter.com/KillYourTV_I2P>. This way is based on qemu, currently qemu failes with the tiny code generator when running in a multi core environement <http://wiki.qemu.org/Features/tcg-multithread> (thanks to LABRADOR).

## Native Platform
There are several ARM platforms
- Chromebook
- Odroid
- Beagle Bone Black
- Olimex
- Cubiboard's
- Raspberry
- ...