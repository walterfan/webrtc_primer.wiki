# General
## Problem
* Why the DTLS handshake failed?

## Solution
* Read RFC https://datatracker.ietf.org/doc/html/rfc6347#page-14 for the handshake flow

```
   Client                                          Server
   ------                                          ------

   ClientHello             -------->                           Flight 1

                           <-------    HelloVerifyRequest      Flight 2

   ClientHello             -------->                           Flight 3

                                              ServerHello    \
                                             Certificate*     \
                                       ServerKeyExchange*      Flight 4
                                      CertificateRequest*     /
                           <--------      ServerHelloDone    /

   Certificate*                                              \
   ClientKeyExchange                                          \
   CertificateVerify*                                          Flight 5
   [[ChangeCipherSpec](https://datatracker.ietf.org/doc/html/rfc6347#ref-ChangeCipherSpec)]                                         /
   Finished                -------->                         /

                                       [ChangeCipherSpec]    \ Flight 6
                           <--------             Finished    /

               Figure 1. Message Flights for Full Handshake
```

* capture packets

* analyze packets

## Discussion

## Reference
* [RFC6347](https://datatracker.ietf.org/doc/html/rfc6347)