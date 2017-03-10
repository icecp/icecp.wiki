# Building NFD on Windows 64-bit Cygwin: tested on Win8.1, Win10

## Prerequisites
install cygwin64, gcc, sqlite3, boost development libraries. If any step below fails, install missing libraries, automake or other tools.

set your proxy variables (https_proxy) to access github.com

## Building the CryptoPP
```
git clone https://github.com/cawka/cryptopp-1
(cd cryptopp-1; make static dynamic install)
```

## Building the NDN-CXX environment

```
git clone https://github.com/named-data/ndn-cxx
cd ndn-cxx
```

Apply the following patch to wscript - essentially it adds _BSD_SOURCE as define to the build compile flags.

```
diff --git a/wscript b/wscript
index ba82eed..21020eb 100644
--- a/wscript
+++ b/wscript
@@ -150,6 +150,8 @@ def build(bld):
         VERSION_PATCH=VERSION_SPLIT[2],
         )
 
+    bld.env.append_unique('DEFINES', ['_BSD_SOURCE'])
+
     libndn_cxx = dict(
         target="ndn-cxx",
         name="ndn-cxx",
```

Now configure and build without the tools; the AR step is necessary to avoid a linker problem
The CXXFLAGS environment is only needed if building for Atom.

```
CXXFLAGS='-march=atom' ./waf configure
ar cr build/libcryptopp.a
./waf
./waf install
cd ..
```

## Building the NFD

```
git clone --recursive https://github.com/named-data/NFD
cd NFD
```

Apply the following patch to wscript - essentially it adds _BSD_SOURCE as define to the configure and build compile flags.

```
diff --git a/wscript b/wscript
index 1f1904b..92fc638 100644
--- a/wscript
+++ b/wscript
@@ -101,6 +101,8 @@ main(int, char**)
 
     conf.check_cxx(header_name='ifaddrs.h', mandatory=False)
 
+    conf.env.append_unique('DEFINES', ['_BSD_SOURCE'])
+
     boost_libs = 'system chrono program_options random thread'
     if conf.options.with_tests:
         conf.env['WITH_TESTS'] = 1
@@ -169,6 +171,8 @@ def build(bld):
         VERSION_PATCH=VERSION_SPLIT[2],
         )
 
+    bld.env.append_unique('DEFINES', ['_BSD_SOURCE'])
+
     core = bld(
         target='core-objects',
         name='core-objects',
```

Now configure and build, the *standard build will fail* due to duplicate symbols in libcryptopp. An empty lib will help.

```
CXXFLAGS='-march=atom' ./waf configure --without-websocket  --without-libpcap
ar cr build/libcryptopp.a
./waf
```

There should be an `nfd.exe` program under `build/bin`.

# Running
1. In the NFD build directory, copy the `nfd.conf.sample` to `nfd.conf` and change the `mcast` setting from yes to no. 

2. Add `/usr/local/lib` to your PATH environment variable.

3. Run nfd.exe like `bin/nfd --config ./nfd.conf` and you should see something like:
```
1463082943.992589 WARNING: [Nfd] Network monitoring is not supported on this platform
1463082943.995372 INFO: [StrategyChoice] setDefaultStrategy /localhost/nfd/strategy/best-route/%FD%04
1463082943.995905 INFO: [InternalForwarderTransport] [id=0,local=internal://,remote=internal://] Creating transport
1463082943.996042 INFO: [FaceTable] Added face id=1 remote=internal:// local=internal://
1463082944.023522 WARNING: [CommandValidator] Wildcard identity is intended for demo purpose only and SHOULD NOT be used in production environment
1463082944.023586 INFO: [CommandValidator] Giving privilege "faces" to identity wildcard
1463082944.023630 INFO: [CommandValidator] Giving privilege "fib" to identity wildcard
1463082944.023671 INFO: [CommandValidator] Giving privilege "strategy-choice" to identity wildcard
1463082944.024774 INFO: [StrategyChoice] changeStrategy(/ndn/broadcast) from /localhost/nfd/strategy/best-route/%FD%04 to /localhost/nfd/strategy/multicast/%FD%01
1463082944.025350 INFO: [StrategyChoice] changeStrategy(/localhost) from /localhost/nfd/strategy/best-route/%FD%04 to /localhost/nfd/strategy/multicast/%FD%01
1463082944.025870 INFO: [StrategyChoice] changeStrategy(/localhost/nfd) from /localhost/nfd/strategy/multicast/%FD%01 to /localhost/nfd/strategy/best-route/%FD%04
1463082944.026435 INFO: [TablesConfigSection] Setting CS max packets to 65536
1463082944.124028 WARNING: [CommandValidator] Wildcard identity is intended for demo purpose only and SHOULD NOT be used in production environment
1463082944.124082 INFO: [CommandValidator] Giving privilege "faces" to identity wildcard
1463082944.124235 INFO: [CommandValidator] Giving privilege "fib" to identity wildcard
1463082944.124305 INFO: [CommandValidator] Giving privilege "strategy-choice" to identity wildcard
1463082944.124812 INFO: [InternalForwarderTransport] [id=0,local=null://,remote=null://] Creating transport
1463082944.124927 INFO: [FaceTable] Added face id=255 remote=null:// local=null://
1463082944.140222 INFO: [InternalForwarderTransport] [id=0,local=contentstore://,remote=contentstore://] Creating transport
1463082944.140299 INFO: [FaceTable] Added face id=254 remote=contentstore:// local=contentstore://
1463082944.145132 WARNING: [PrivilegeHelper] Dropping privileges is not supported on this platform
1463082944.162414 INFO: [AutoPrefixPropagator] Load auto_prefix_propagate section in rib section
1463082944.163270 INFO: [AutoPrefixPropagator] Load auto_prefix_propagate section in rib section
1463082944.163396 INFO: [RibManager] Listening on: /localhost/nfd/rib
1463082944.175366 INFO: [RibManager] Start monitoring face create/destroy events
1463082944.189433 INFO: [UnixStreamTransport] [id=0,local=unix:///var/run/nfd.sock,remote=fd://17] Creating transport
1463082944.189524 INFO: [FaceTable] Added face id=256 remote=fd://17 local=unix:///var/run/nfd.sock
1463082944.208227 INFO: [AutoPrefixPropagator] local registration only for /localhost/nfd/rib
```


