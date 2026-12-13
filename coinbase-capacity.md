```
  Title: Stratum V1 Coinbase Capacity Extension
  Author: Ryan Kuester (256 Foundation) <rkuester@insymbols.com>
          Skot (256 Foundation) <skot@bitnet.cx>
  Status: Draft
  Type: Specification
  Created: 2026-12-13
  License: BSD-2-Clause
  Requires: Stratum V1, BIP 310
```

## Abstract

This document specifies a Stratum V1 mining.configure extension
named coinbase-capacity. A mining client uses it to advertise the
largest binary coinbase transaction, in bytes (Bitcoin's non-witness
encoding, not Stratum's hexadecimal encoding), that it can accept in
a mining.notify job. Pools that pay miners directly in the coinbase
currently cap output counts conservatively so they do not overflow
fixed buffers in legacy firmware. With this extension, capable
clients can advertise higher capacity and receive larger coinbases,
while legacy clients and non-supporting servers continue unchanged.

## Table of Contents

- [1. Motivation](#1-motivation)
- [2. Conventions Used in This Document](#2-conventions-used-in-this-document)
- [3. Extension Specification](#3-extension-specification)
    - [3.1. Extension Name and Parameter](#31-extension-name-and-parameter)
    - [3.2. Definition of Capacity](#32-definition-of-capacity)
    - [3.3. Minimum Value](#33-minimum-value)
    - [3.4. Request Rules](#34-request-rules)
    - [3.5. Server Behavior and Response](#35-server-behavior-and-response)
    - [3.6. Session Lifetime](#36-session-lifetime)
- [4. Worked Examples](#4-worked-examples)
    - [4.1. Wire Exchanges](#41-wire-exchanges)
    - [4.2. Sizing from a Receive Buffer](#42-sizing-from-a-receive-buffer)
    - [4.3. Payout Outputs by Capacity](#43-payout-outputs-by-capacity)
- [5. Backwards Compatibility](#5-backwards-compatibility)
- [6. Security Considerations](#6-security-considerations)
- [7. Rationale](#7-rationale)
- [8. References](#8-references)
    - [8.1. Normative References](#81-normative-references)
    - [8.2. Informative References](#82-informative-references)
- [Copyright](#copyright)
- [Authors' Addresses](#authors-addresses)

## 1. Motivation

Some Bitcoin mining pools pay miners directly through outputs in the
coinbase transaction rather than in separate payout transactions.
When a pool serves hundreds or thousands of miners, that coinbase
can grow to tens of kilobytes. Because Stratum V1 encodes coinb1
and coinb2 in hexadecimal, each coinbase byte takes two bytes on
the wire inside mining.notify.

Deployed ASIC firmware often parses mining.notify into fixed-size
buffers. Measurements on stock Bitmain firmware show job-message
limits around 3,072 bytes on a 2021 S19j Pro build (roughly 1 KiB of
coinbase) and 5,120 bytes on 2022 S19j Pro and 2026 S21 Pro+ builds
(roughly 3 KiB of coinbase). To avoid breaking those miners, pools
restrict the number of coinbase outputs they send to unrecognized
connections.

Identifying capable miners by mining.subscribe user-agent
fingerprinting is fragile. Fingerprinting misses new or custom
firmware, breaks when version strings change, and cannot reflect
limits that are configurable at runtime or that differ when the same
firmware runs on platforms with different memory budgets.

The coinbase-capacity extension replaces fingerprinting with an
explicit capability advertisement through BIP 310's mining.configure
request [BIP310]. Existing clients send nothing new, pools that do
not implement the extension ignore it, and supporting pools gain an
explicit byte limit they can rely on per connection.

## 2. Conventions Used in This Document

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in
BCP 14 [RFC2119] [RFC8174] when, and only when, they appear in all
capitals, as shown here.

This document uses the terminology and wire conventions of [SV1],
including mining.configure, mining.notify, coinb1, coinb2,
extranonce1, and extranonce2_size.

## 3. Extension Specification

### 3.1. Extension Name and Parameter

The extension is negotiated through mining.configure ([SV1],
Section 7.1; [BIP310]).

Extension name (in params[0]):

```
coinbase-capacity
```

Request parameter (in params[1]):

-   coinbase-capacity.bytes (integer, REQUIRED): the maximum binary
    size of a coinbase transaction, in bytes (Bitcoin's non-witness
    encoding, not hexadecimal JSON text), that the client can
    accept. The value MUST be a JSON integer greater than or equal
    to 4096 (Section 3.3). Fractional numbers and strings MUST NOT
    be sent.

The extension defines no result parameters.

### 3.2. Definition of Capacity

coinbase-capacity.bytes measures the binary byte length of the
complete coinbase transaction in Bitcoin's non-witness (legacy)
encoding, constructed per [SV1], Section 9.2:

```
coinbase_bytes = len(coinb1) + len(extranonce1)
                 + extranonce2_size + len(coinb2)
```

where len(coinb1), len(extranonce1), and len(coinb2) are decoded
binary byte lengths, not hexadecimal character counts.

Because coinb1 and coinb2 are hexadecimal strings on the wire, each
coinbase byte takes two bytes in mining.notify. A client that
buffers complete mining.notify lines MUST account for this 2x
expansion plus the fixed JSON fields and merkle_branches array when
choosing the value it advertises (Section 4.2). A streaming client
that hashes coinb1 and coinb2 incrementally without buffering the
full line may advertise a limit up to its own streaming cap or
Bitcoin's consensus ceiling.

Under Bitcoin consensus rules, coinbase bytes are non-witness data
and count 4 weight units each toward the 4,000,000-weight-unit block
limit, so a valid block's coinbase cannot exceed 999,919 bytes
(after the 80-byte header and 1-byte transaction count). A client
that can accept any consensus-valid coinbase MAY advertise 1000000
(or 999919); servers clamp any advertised value to their own maximum
and to consensus limits.

### 3.3. Minimum Value

Clients MUST NOT advertise a coinbase-capacity.bytes value below
4096.

This floor sits above the coinbase capacity of stock legacy
firmware (roughly 1--3 KiB) and well above what deployed pools send
to unrecognized clients (roughly 150--750 bytes across live captures
of public pools, including OCEAN's fallback coinbase). A client that
cannot accept at least 4096 bytes of coinbase SHOULD omit the
coinbase-capacity extension rather than advertising a smaller
number.

A server receiving a value below 4096, or a non-integer value, MUST
NOT shrink its coinbases below its normal default to accommodate it;
the server SHOULD ignore the extension (or answer
"coinbase-capacity": false) and treat the connection as if the
extension had not been sent.

### 3.4. Request Rules

A client advertising coinbase-capacity MUST include
"coinbase-capacity" in the extension list (params[0]) and
"coinbase-capacity.bytes" in the parameter object (params[1]). A
client MUST NOT omit params[1].

When requesting version-rolling in the same mining.configure
request, the client SHOULD list "version-rolling" before
"coinbase-capacity" in params[0]. Some deployed Stratum V1 servers
ignore the entire mining.configure request if the first extension
name is unknown (Section 5).

### 3.5. Server Behavior and Response

coinbase-capacity is a one-way capability advertisement from the
client. The server MAY use the advertised limit or ignore it.

A server that supports this extension SHOULD include
"coinbase-capacity": true in the mining.configure result when it
accepts the client's advertised capacity, or
"coinbase-capacity": false if the value is invalid (such as below
4096) or if the server declines to use it.

When a server uses the advertised capacity, each mining.notify job
it sends on the connection SHOULD have coinbase_bytes less than or
equal to the client's advertised coinbase-capacity.bytes. The
server is never required to send coinbases larger than its own
policy or template needs.

The client MUST NOT depend on receiving "coinbase-capacity": true
to proceed with the session. Most deployed V1 servers omit unknown
extension names from the mining.configure result rather than
returning false ([SV1], Section 7.1). Whether the server answers
true, answers false, or omits the key, the client continues the
session normally and still enforces its own receive limits on
incoming mining.notify messages.

### 3.6. Session Lifetime

A client's advertised coinbase capacity is fixed for the life of the
session; mid-session renegotiation is not permitted. Clients SHOULD
advertise coinbase-capacity in the initial mining.configure request
before mining.subscribe.

If a client sends a later mining.configure request during the same
session (for example, to renegotiate another extension per
[BIP310]), it MUST either omit coinbase-capacity or repeat the exact
coinbase-capacity.bytes value advertised initially. A client MUST
NOT advertise a different value within the same session.

On any subsequent mining.configure request in the same session, a
server MUST keep the coinbase-capacity.bytes value accepted at
session start, ignoring both any changed value and the omission of
coinbase-capacity. If the client sent a conflicting value, the
server MAY answer "coinbase-capacity": false on that request. To
change its advertised capacity, a client MUST open a new connection.

## 4. Worked Examples

### 4.1. Wire Exchanges

A fixed-buffer client with a 64 KiB mining.notify line limit
advertising 31,744 bytes of coinbase capacity against a supporting
server:

```
C: {"id": 1, "method": "mining.configure",
    "params": [["version-rolling", "coinbase-capacity"],
               {"version-rolling.mask": "1fffe000",
                "version-rolling.min-bit-count": 2,
                "coinbase-capacity.bytes": 31744}]}
S: {"id": 1, "error": null,
    "result": {"version-rolling": true,
               "version-rolling.mask": "1fffe000",
               "coinbase-capacity": true}}
```

The same request against a deployed V1 server that does not
implement coinbase-capacity (the server omits the unknown extension
key, grants version rolling, and the session proceeds normally):

```
C: {"id": 1, "method": "mining.configure",
    "params": [["version-rolling", "coinbase-capacity"],
               {"version-rolling.mask": "1fffe000",
                "version-rolling.min-bit-count": 2,
                "coinbase-capacity.bytes": 31744}]}
S: {"id": 1, "error": null,
    "result": {"version-rolling": true,
               "version-rolling.mask": "1fffe000"}}
```

A streaming client that hashes coinb1 and coinb2 incrementally
advertising full consensus coinbase capacity:

```
C: {"id": 1, "method": "mining.configure",
    "params": [["version-rolling", "coinbase-capacity"],
               {"version-rolling.mask": "1fffe000",
                "version-rolling.min-bit-count": 2,
                "coinbase-capacity.bytes": 1000000}]}
S: {"id": 1, "error": null,
    "result": {"version-rolling": true,
               "version-rolling.mask": "1fffe000",
               "coinbase-capacity": true}}
```

### 4.2. Sizing from a Receive Buffer

A client that buffers an entire mining.notify line before parsing
derives coinbase-capacity.bytes from its line buffer cap by
reserving space for JSON framing, fixed fields (job_id, prevhash,
version, nbits, ntime, clean_jobs), and merkle_branches, then
halving the remainder for hexadecimal encoding.

For example, a client with a 65,536-byte (64 KiB) line buffer:

1.  Reserve 2,048 bytes for JSON framing, fixed fields, and up to
    about 25 merkle branches (~67 bytes per branch in JSON).
2.  Remaining space for coinb1 and coinb2 hex strings:
    65536 - 2048 = 63488 bytes.
3.  Divide by 2 for hexadecimal encoding:
    63488 / 2 = 31744 raw bytes.
4.  Advertise "coinbase-capacity.bytes": 31744.

Since extranonce1 and extranonce2 are not sent inside
mining.notify, a job with coinbase_bytes <= 31744 produces at most
31744 * 2 = 63488 hex bytes of coinb1 and coinb2, leaving at least
2,048 bytes of headroom inside the 65,536-byte line buffer.

### 4.3. Payout Outputs by Capacity

A typical SegWit coinbase transaction has about 124 bytes of fixed
overhead (4-byte version, 1-byte input count, 36-byte coinbase
prevout, ~25-byte scriptSig including block height, pool tag, and
extranonces, 4-byte sequence, 3-byte output count varint, 47-byte
witness commitment output, and 4-byte locktime). Each payout output
adds 31 bytes for P2WPKH, 34 bytes for P2PKH, or 43 bytes for P2TR
or P2WSH.

The table below shows approximate payout output counts and typical
mining.notify line lengths (assuming 12--13 merkle branches, about
1,100 bytes of non-coinbase JSON) for representative capacities:

| Advertised bytes | P2WPKH (31 B) | P2PKH (34 B) | P2TR (43 B) | Approx. notify line |
|-----------------:|--------------:|-------------:|------------:|--------------------:|
|             4096 |           128 |          116 |          92 |            ~9.3 KiB |
|             8192 |           260 |          237 |         187 |           ~17.5 KiB |
|            16384 |           524 |          478 |         378 |           ~33.9 KiB |
|            31744 |          1020 |          930 |         735 |           ~64.6 KiB |
|            65536 |          2110 |         1923 |        1521 |          ~132.2 KiB |
|          1000000 |         32254 |        29408 |       23252 |          ~2.00 MiB  |

On the server side, before sending a mining.notify job on a
connection that advertised coinbase-capacity.bytes, the server
checks:

```
len(coinb1) + len(extranonce1) + extranonce2_size + len(coinb2)
    <= coinbase_capacity_bytes
```

For example, if a client advertises 4096, a pool building P2TR
payouts with 124 bytes of coinbase overhead can include up to
floor((4096 - 124) / 43) = 92 P2TR outputs (124 + 92 * 43 = 4080
bytes, which is <= 4096). If a client advertises 31744, the same
pool can include up to floor((31744 - 124) / 43) = 735 P2TR outputs
(or 1020 P2WPKH outputs).

## 5. Backwards Compatibility

Live testing on 2026-12-11 against 21 public pools and a local
Hydrapool instance, together with a source review of open-source
Stratum V1 servers (DATUM gateway, ckpool, public-pool, Miningcore,
Hydrapool/p2poolv2, btcpool, SRI translator, NOMP, yiimp, slush
stratum-mining, and eloipool), verified that sending
coinbase-capacity after version-rolling in mining.configure
preserves version rolling, job delivery, and share acceptance across
all tested servers.

Key findings from live testing and source review:

-   Extension ordering matters. ViaBTC leaves the entire
    mining.configure request unanswered if coinbase-capacity
    appears before version-rolling, causing clients to time out and
    mine without version rolling. Listing version-rolling first
    avoids this (Section 3.4).

-   Sending coinbase-capacity alone can stall against some V1
    pools. Hydrapool (p2poolv2), ViaBTC, and Kryptex leave
    mining.configure unanswered when version-rolling is absent, and
    ckpool and public-pool grant version rolling unasked. Clients
    that already request version-rolling avoid this by combining
    both extensions in one request; clients that do not request
    version-rolling must still apply a configure timeout ([SV1],
    Section 7.1).

-   Always include params[1]. DATUM gateway closes the connection
    if mining.configure omits the second element of params.

-   Expect omitted keys in the response. Most deployed servers
    (including OCEAN, DATUM, ckpool, public-pool, AntPool, ViaBTC,
    Poolin, EMCD, SecPool, Miningcore, and Hydrapool) omit unknown
    extension names from result rather than answering false. Only a
    minority (including Braiins, F2Pool, Foundry, Luxor,
    SpiderPool, Kryptex, unMineable, zsolo, btcpool, and SRI main)
    answer "coinbase-capacity": false.

## 6. Security Considerations

Untrusted client values. A server MUST treat
coinbase-capacity.bytes as an upper bound on the coinbase it may
send, never as a memory allocation size. A malicious client sending
a huge integer (such as 4000000000000) MUST NOT cause the server to
allocate memory proportional to that value; the server clamps the
value to its own maximum template size.

Untrusted server jobs. Advertising coinbase-capacity does not
replace client-side receive bounds. A client MUST still enforce its
own maximum line or coinbase length when reading mining.notify, and
close the connection if a misbehaving server exceeds it.

Privacy. Advertising a specific byte limit adds a minor
fingerprinting signal alongside user-agent strings and info
extension fields ([SV1], Section 14). Clients that wish to reduce
fingerprint entropy may round their advertised capacity down to a
common power of two or standard tier (such as 4096, 16384, 31744,
65536, or 1000000).

## 7. Rationale

Bytes rather than output counts. Output sizes vary by script type
(31 bytes for P2WPKH, 34 for P2PKH, 43 for P2TR or P2WSH, and
larger for multisig or OP_RETURN outputs). Client memory and receive
buffers are bounded in bytes, not outputs, so a byte limit maps
directly to hardware and parser constraints regardless of payout
script mix.

4096-byte minimum floor. The extension exists to opt capable
connections into larger coinbases, never to ask pools to shrink
below what they already send to legacy miners. Live captures across
16 public pools show fallback coinbases of 156--748 bytes (with
OCEAN largest at 748 bytes for an unrecognized user agent), and
measurements on stock Bitmain firmware show coinbase ceilings of
roughly 1 KiB (2021 S19j Pro) to 3 KiB (2022 S19j Pro and 2026 S21
Pro+). Setting the floor at 4,096 bytes sits safely above both
legacy baselines (~92--128 payout outputs), so a pool can treat any
valid coinbase-capacity.bytes value as a safe increase over its
default without special handling for tiny values.

One-way advertisement. Requiring negotiation or a mandatory server
acknowledgment would complicate fallback against deployed V1 pools
that omit unknown keys in mining.configure. Treating the parameter
as a pure capability advertisement lets clients send it
unconditionally alongside version-rolling and proceed identically
whether the server supports it or ignores it.

Fixed per session. Allowing mid-session renegotiation introduces
in-flight job races when a client lowers its limit while larger
jobs are already on the wire, and adds state complexity for little
gain. A client's receive capacity rarely changes during a
connection; reconnecting when it does keeps both sides simple.

## 8. References

### 8.1. Normative References

[SV1]      Kuester, R. and K. Singh, "The Stratum V1 Mining
           Protocol", 256 Foundation draft, August 2026.

[RFC2119]  Bradner, S., "Key words for use in RFCs to Indicate
           Requirement Levels", BCP 14, RFC 2119, March 1997.

[RFC8174]  Leiba, B., "Ambiguity of Uppercase vs Lowercase in
           RFC 2119 Key Words", BCP 14, RFC 8174, May 2017.

[BIP310]   Braiins Systems, "Stratum protocol extensions",
           BIP 310, 2018,
           <https://github.com/bitcoin/bips/blob/master/bip-0310.mediawiki>.

### 8.2. Informative References

None.

## Copyright

This document is licensed under the BSD-2-Clause license.

## Authors' Addresses

```
Ryan Kuester
256 Foundation

Email: rkuester@insymbols.com


Skot
256 Foundation

Email: skot@bitnet.cx
```
