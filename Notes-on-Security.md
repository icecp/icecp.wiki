This is a summary of the security components of ICECP.

## Design Goals

* Message-oriented security: As in Information-Centric Networking (ICN), security "goes with" messages

* Security is a node-only feature: Security is completely delegated to ICECP node, i.e., modules do not need to take care of message encryption, signature, etc.; instead, this should be handled automatically by ICECP node within a channel

* Flexibility: Security should be configurable, to better adapt to different scenarios, and future needs



## Security - enabling tools 

### Key Manager

The key manager is the repository that ICECP node uses to store/maintain keys. The interface for ICECP key manager is `KeyManager`. Key manager API allows to store both key pairs, symmetric keys, and certificates. 

ICECP node provides one implementation of `KeyManager`, i.e., `KeyStoreBasedManager`, which is based on Java `java.security.KeyStore`. The existing implementation comprises two key stores, a regular key store for node keys, and a trust store, which contains all the cartificates (only X.509) that are trusted. 

Currently, a node has a unique key manager; however, similar to channels, each key manager has an associated provider class `KeyManagerProvider`, and the interface `KeyManagers`, and implementation `KeyManagersImpl`, collect all the available providers, and provide an API for key mananger creation based on its unique ID (a `String`).

### Pipeline

[[https://github.intel.com/iSPA/ICECP-node/blob/master/doc/Pipeline.png]]

To meet the flexibility requirements for ICECP, in terms of both  security operations on the exchanged messages, and/or other processing operations, we use a `Pipeline`. At a high level, a pipeline is simply an ordered list of operations that takes an input of some type `I`, makes some transformations on it, and outputs an object of some (subtype of) type `O`; this is performed by the method `O execute(I input)`. The pipeline may be invertible, and in that case, it takes as input a object of type `O`, and outputs an object of type `I`, via the method `I executeInverse(O input)`. Both `execute` and `executeInverse` may fail, and in this case throws a `PipelineException`.
Each operation exposes two methods (defined by the `Operation` interface): (1) `O execute(I input)` and (2) `I executeInverse(O input)`.

The rationale behind the use of a pipeline is that it can capture all the required transformations on a message before sending it to the network, being it encryption, signing, or specific formatting. 
Security operations can be described by attributes - each channel is associated with a set of attributes specifying several security security properties, such as if messages are encrypted, signed, which encryption scheme to use, etc.

An operation extends the abstract class `Operation<I,O>`, and defines its two methods: `execute` and `executeInverse`. An example is `FormattingOperation<T extends Message>`, which extends `Operation<T,InputStream>`, and represents an operation in a pipeline, that uses a `Format` to encode/decode a message. Each operation is instantiated via an associated provider that implements `OperationProvider<I,O>`. Providers are loaded via Java SPI, and expose a unique method `buildOperation(Node node, Attributes attributes)` that takes as input a reference to `Node` and a set of attributes based on which building the operation; the idea behind passing-in a reference to `Node` is letting the provider fetch all the required info (in terms of references, such as a reference to node's `KeyStore`) that the node can supply. Providers are registered into a `Operations` container; the simplest implementation is `OperationsImpl` which simply keeps a key-value hash map of the registered operation providers. 

Operations are described by attributes, which contain all the necessary information to build an operation. For example, `FormattingOperation` can be described by a `FormattingAttribute`, which specifies message type as a `Token<T>` and `Format<T>` to use (`T extends Message`). The class `FormatProvider` fetches a `FormattingAttribute` from the list of supplied attributes, extracts the above info from it, and uses them to create a new instance of `FormattingOperation` (if the attribute is not available, it simply builds a `FormattingOperation` using a default format).

A pipeline can be composed based on attributes, using the class `PipelineFactory`. `PipelineFactory` takes as input an instance of `Operations`, which keeps all the available operation providers, input and output type, `resp I extends Message` and `O extends InputStream`, for the pipeline. The API of `PipelineFactory` is simple, so that the pipeline can be created as:

```java
    PipelineFactory pipelineFactory = new PipelineFactory(operations, 
           InputTypeMessage.class, SomeInputStream.class);
    ...
    Pipeline pipeline = pipelineFactory.createPipeline(attributes);
```



### Trust Model

Informally, the term "trust model" describes the decision process that allows a node to decide whether a certain message is "trusted" or not. This, in general is cryptographically enforced by means of digital signatures (e.g., using RSA), placed on each message, and certificates (e.g., X.509), each of which uniquely identifies an entity (corporation, user, node, etc.) and binds it to a (public/private) key pair. 
In the simplest cases, such as, in presence of a hierarchical trust model, i.e., a PKI rooted at some known trusted authority, trust verification consists in checking whether the "certificate that signed a message" (i.e., the private key associated to the certificate) can be connected to a know trusted certificate through a so called "chain of trust". Besides PKI, there are several other examples of trust models, such as the decentralized Web-of-Trust, used by PGP, or others based on reputation systems (proposed in the academic literature). All of them share common aspects:

* Message origin, authenticity and trust verification, are enabled by means of digital signatures;
* Trust is placed on the certificate (and thus on the public key) of the signer;

ICECP allows support for multiple trust models, abstracting them via a common interface `TrustModel<S extends SecretKey, K extends Key>` that exposes two methods:

* `S fetchSigningKey(URI signingKeyId)`, which fetches and returns a subclass of `SecretKey` that can be used by the caller to enforce trust, that is, to sign a specific piece of data, according to a given signature scheme.

* `K fetchVerifyingKey(URI verifyingKeyId)`, which fetches the key (identified by the given URI), tipically a public key, to use to verify a signature, evaluates the trust on the key, and returns it iif is "suffucuently trusted" according to the specific trust model implementation. If not, the method should raise an exception  `TrustModelException`.





### Putting all together

When a module wants to open a channel `{transport}:/com/intel/ICECP/channel/{someId}`, it triggers the following operations (only security relevant operations are shown):

1. ICECP node verifies module's permissions to check whether the module is allowed to performed the required operation

2. Module supplies channel attributes; alternatively, ICECP node may directly fetch channel attributes, e.g., from a local repository, or from some default authenticated channel (in case of a central channel configuration repository)

3. Based on channel attributes, ICECP node builds a pipeline (using `PipelineFactory`) for the channel, as an ordered list of operations (see `AsymmetricSigningOperation` or `SymmetricEncryptionOperation`); sent and received messages will always traverse a channel pipeline, for example, to be encrypted, signed and encoded into JSON, when sent, and to be decoded into a `SignedMessage`, to verify its signature, and decrypt the payload.


## Security Code

Security code is contained in tree Maven projects: `ICECP-core`, `ICECP-node`, `ICECP-tpm`.

Project `ICECP-core`, package `com.intel.ICECP.core.security`. Contains base interfaces and classes for security, including:

* `crypto`, which contains wrappers for `java.security.*` classes representing keys, chipers, signature, and MAC schemes.
* `keymanagement`, containing the basic interface for a key manager entity, `ICECPKeyManager`, and its provider class `ICECPKeyManagerProvider`.
* `trust`, which contains trust model related interfaces.

Project `ICECP-node`, package `com.intel.ICECP.node.security`. Contains node's implementation of cryptographic schemes and keys, key management classes, such as a key manager `KeyStoreBasedManager` based on <a target="_blank" href="https://docs.oracle.com/javase/8/docs/api/java/security/KeyStore.html">`java.security.KeyStore`</a>, and the implementation of some trust models (`trust.impl`)

Project `ICECP-node`, package `com.intel.ICECP.node.pipeline`. Contains pipeline related classes, such as node's implementation of a pipeline `PipelineImpl`, relevant operations, such as `AsymmetricSigningOperation` or `SymmetricEncryptionOperation` (for security), but also `FormattingOperation` for message formatting, and classes for building a pipeline (`OperationsImpl` and `PipelineFactory`).

Project `ICECP-tpm`, package `com.intel.ICECP.node.security`. Contains a C library for the interaction with TPM 1.2, using TrouSerS library, and a JNI for ICECP. Currently, the code works for Linux only, tested on Ubuntu 12.04 and 14.04 32 bit, with TrouSerS library v0.3.13, and using the open source <a href="https://github.com/PeterHuewe/tpm-emulator" target="_blank">TPM 1.2 emulator</a> from ETH Zurich, and the <a href="http://ibmswtpm.sourceforge.net/#SoftwareTPM" target="_blank">TPM 1.1/1.2 emulator</a> from IBM.
The C library is located in `ICECP-tpm/src/main/jni/tss1.2`, and can be compiled from the main project folder by using the provided `Makefile`. Tests are located in `ICECP-tpm/src/test/jni/tss1.2` and have a local `Makefile` that can be used. In order to run the tests, both the emulator daemon (`tpmd`) and TrouSerS daemon (`tcsd`) must be running. Two bash scripts (`run_simulator.sh` and `run_tcsd.sh`) are provided in the project home.