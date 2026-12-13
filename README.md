# Stratum V1 Coinbase Capacity Extension

**Status: Early draft.** This specification is an early working
draft for review and discussion. Details, field names, and
requirements are subject to change; do not treat it as final or
rely on it as a published standard yet.

## Overview

[coinbase-capacity.md](coinbase-capacity.md) specifies a Stratum V1
`mining.configure` (BIP 310) extension that lets a mining client
advertise the largest binary coinbase transaction it can accept, in
bytes (Bitcoin's non-witness encoding, not Stratum's hexadecimal
encoding). Pools that pay miners directly in the coinbase can use it
to send larger coinbases to capable clients without changing
behavior for legacy firmware or non-supporting pools.

## License

BSD-2-Clause.
