# Session Layer

[TOC]



## Res
### Related Topics
↗ [Remote Procedure Call (RPC)](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Operating%20System%20&%20OS%20Kernel%20%28Theory%20Part%29/OS%20IO%20System/IO%20Generality%20%28via%20Abstraction%29/🛜%20Network%20Sockets/Remote%20Procedure%20Call%20%28RPC%29.md)
↗ [Transportation (& Session) Layer Security Protocols](../../../../CyberSecurity/Network%20%28&%20Communication%29%20Security/Network%20Security%20Mechanisms/🏇%20Network%20Security%20Protocol%20Stacks/🚉%20Transportation%20%28&%20Session%29%20Layer%20Security%20Protocols/Transportation%20%28&%20Session%29%20Layer%20Security%20Protocols.md)


### Other Resources



## Intro
> 🔗 https://en.wikipedia.org/wiki/Session_layer

The session layer provides the mechanism for opening, closing and managing a session between end-user application processes, i.e., a semi-permanent dialogue. Communication sessions consist of requests and responses that occur between applications. Session-layer services are commonly used in application environments that make use of ↗ [Remote Procedure Call (RPC)](../../../👷🏾‍♂️%20Computer%20%28Host%29%20System/Operating%20System%20&%20OS%20Kernel%20%28Theory%20Part%29/OS%20IO%20System/IO%20Generality%20%28via%20Abstraction%29/🛜%20Network%20Sockets/Remote%20Procedure%20Call%20%28RPC%29.md).

An example of a session-layer protocol is the OSI protocol suite session-layer protocol, also known as X.225 or ISO 8327. In case of a connection loss this protocol may try to recover the connection. If a connection is not used for a long period, the session-layer protocol may close it and re-open it. It provides for either full duplex or half-duplex operation and provides synchronization points in the stream of exchanged messages.

Other examples of session layer implementations include Zone Information Protocol (ZIP) – the AppleTalk protocol that coordinates the name binding process, and Session Control Protocol (SCP) – the DECnet Phase IV session-layer protocol.

Within the service layering semantics of the OSI network architecture, the session layer responds to service requests from the presentation layer and issues service requests to the transport layer.



## Ref

