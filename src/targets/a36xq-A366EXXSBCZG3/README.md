# a36xq-A366EXXSBCZG3

Device-tested target profile for the Canadian Galaxy A36 5G:

```text
model: SM-A366E
device: a36xq
firmware: A366EXXSBCZG3
display build: BP4A.251205.006.A366EXXSBCZG3
fingerprint: samsung/a36xqnsxx/a36xq:16/BP4A.251205.006/A366EXXSBCZG3_ODMACZF2:user/release-keys
kernel: 6.6.98-android15-8-33419078-abogkiA366EXXSBCZG3-4k
page size: 4096
```

All offsets and the P0 fingerprint table are derived from the exact AYG1
kernel. The physical P0 offset and virtual kernel base are handled separately;
the virtual base is recovered from the live `ashmem_misc.fops` pointer and is
never treated as a firmware constant.

Generate the 32-row fingerprint table from the raw kernel Image with:

```sh
tools/generate_p0_fingerprint.pl Image 0x1f0000 p0_fingerprint.h
```

Build with Android NDK r29:

```sh
make TARGET=a36xq-A366EXXSBCZG3 ANDROID_NDK_HOME=/path/to/android-ndk
```

The hardware validation and release hashes are recorded in
[`docs/SM-A366W-A366EXXSBCZG3.md`](../../../docs/SM-A366W-A366EXXSBCZG3.md).
