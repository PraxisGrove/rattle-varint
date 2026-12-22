# rattle-varint

Multi-format variable-length integers (`ULEB128`, `SLEB128`, ZigZag, RFC 9000 QUIC VarInt) & Elias Gamma / Golomb-Rice bitstreams — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_varint`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_varint_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
