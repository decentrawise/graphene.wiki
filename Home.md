# Developer Wiki

### Building
**Graphene Protocol requires a 64-bit operating system to build.**

First create a `build` directory and enter it, in order to setup the build files into.

**Graphene Protocol requires the [Boost](https://www.boost.org/) version in the range of [1.58, 1.83].** Versions earlier than 1.58 are NOT supported. Newer versions may work, but have not been tested. If your system Boost version is not supported, you need to manually provide a supported version of Boost and specify it to CMake using `-DBOOST_ROOT`, E.G.

```
cmake -DBOOST_ROOT=~/boost160 ..
```

**Graphene Protocol requires the [OpenSSL](https://openssl.org/) version of the `1.0.x` or `1.1.x` series.** OpenSSL v3 and newer are NOT supported. If your system OpenSSL version is newer, you need to manually provide an older version of OpenSSL and specify it to CMake using `-DOPENSSL_INCLUDE_DIR`, `-DOPENSSL_SSL_LIBRARY`, and `-DOPENSSL_CRYPTO_LIBRARY`, or `-DOPENSSL_ROOT_DIR`, E.G.

```
cmake -DOPENSSL_INCLUDE_DIR=/usr/include/openssl-1.0 -DOPENSSL_SSL_LIBRARY=/usr/lib/openssl-1.0/libssl.so -DOPENSSL_CRYPTO_LIBRARY=/usr/lib/openssl-1.0/libcrypto.so ..
```
or
```
cmake -DOPENSSL_ROOT_DIR=/usr/local/openssl-1.1 ..
```

### Platform Specific Instructions

* [[Ubuntu Linux (64-bit)|Building-on-Ubuntu]]
* [[macOS|Building-on-macOS]]
* [[Windows|Building-on-Windows]]

### Nodes Operators
* [[Load-Balancing with HaProxy]]
* [[Manage your Nodes using Screen]]
* [[Memory Reduction for Nodes]]
* [[ElasticSearch Plugin]]
* [[Delayed Node]]
* [[Debug Node]]
* [[Public Testnet]]

### Wallet
* [[Cli Wallet Cookbook]]
* [[Import Account to Cli Wallet]]
* [[Wallet Backup]]

### Architecture
* [[Graphene Architecture]]
* [[Blockchain Objects]]
* [[Node Initialization]]
* [[P2P Network Protocol]]
* [[Threading]]
* [[Producer RNG]]
* [[Producer Scheduler]]
* [[General API|API]]
* [[Websocket Subscriptions]]
* [[Howto Propose Committee Actions]]

### Contributing
* [[Contribution Guide]]
* [[Git Flow]]
* [[Coding Style / Guide|Coding-Style-Guide]]
* [[Developer Tips]]
* [[Embeded Genesis]]
* [[Testing]]
* [[Private Testnet]]

### Integration (exchanges and platforms)
* [[Monitoring Accounts]]

### Block Producers
* [[How to Become an Active Producer]]
* [[How to Setup a Testnet Node]]
