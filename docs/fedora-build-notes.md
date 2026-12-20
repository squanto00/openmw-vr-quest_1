# Building on Fedora (problems we hit)

- Android cmdline-tools need Java 17 to run sdkmanager; the Gradle build
  (AGP 7.2.2) needs Java 11. Switch JAVA_HOME between them.
- NDK r21's make_standalone_toolchain.py needs distutils:
  `sudo dnf install python3-setuptools`.
- The NDK bundles GNU make 4.2.1, which can't read make 4.4's jobserver
  ("invalid --jobserver-auth string 'fifo:...'"). Replace both copies with
  the system make: toolchain/ndk/prebuilt/linux-x86_64/bin/make and
  toolchain/arm64/bin/make -> /usr/bin/make.
- Scripts from some repos lose their executable bit: `chmod +x *.sh`.
- Install: git gcc gcc-c++ make cmake ninja-build python3 curl unzip
  android-tools pkgconf-pkg-config autoconf automake libtool.
- SDK packages: platform-tools, platforms;android-34, build-tools;30.0.3.
