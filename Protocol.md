# Protocol

A radio frame is one short message from the transmitter. For a gentle explanation, start with [How it works](How-It-Works). This page summarises the supported radio and frame layout; the exact recurrence, decoder conventions and offsets are in [docs/PROTOCOL.md](https://github.com/Spicynostalgia/ha-taggle/blob/main/docs/PROTOCOL.md).

This describes the supported receive path, not every Taggle generation. Unknown fields stay uninterpreted. A CRC detects accidental errors; it does not authenticate a transmitter.

## Radio summary

| Setting | Value |
| --- | --- |
| SDR centre / samples | **922.2 MHz**, **2.4 MS/s**, unsigned 8-bit interleaved I/Q |
| Target carrier | About **921.995 MHz**; acquisition searches ±100 kHz around the expected baseband offset |
| Modulation | **BPSK**, about **1172.66 coded symbols/s** |
| Spreading | **4095-chip m-sequence per coded bit**, about **4.802 Mchip/s** on the nominal ADC clock |
| PN polynomial | **x^12+x^9+x^6+x^5+x^2+x+1**, packed as `0x1267` |
| Preamble | **104 constant symbols** |
| Error coding | Rate **1/2**, constraint length **7**, masks **`0x6d`, `0x4f`** (octal 155, 117 in the documented convention) |
| Coded body lengths | **288 / 336 / 384 bits** for 18 / 21 / 24-byte decoded frames; total **392 / 440 / 488 symbols** including preamble |

The fitted symbol period is near 2046.625 ADC samples and is refined per burst; absolute clock accuracy is not established. The configured centre must retain the supported carrier band. This is not a whole-band scan of 915–928 MHz.

## Technical detail: frame layout

Indices below are **zero-based, MSB-first**, after channel decoding. `N` is the decoded frame length in bits. The 20-bit ID and following fields are nibble-aligned rather than ordinary byte-aligned fields.

| Bits | Meaning |
| --- | --- |
| 0–7 | `0xc0` sync/header marker |
| 8–27 | 20-bit transmitter ID |
| 28–35 | Header CRC; residue over bits 8–35 is zero |
| 36 through N−17 | Format-dependent body |
| N−16 through N−9 | Full-frame CRC-8 |
| N−8 through N−1 | Zero tail byte, which flushes the convolutional encoder |

Both CRCs use polynomial **`0x07`**, initial zero, xorout zero and no reflection. The frame CRC covers bits **8 through N−17**, excluding sync, checksum and tail. The decoder tries exact inversion, then hard-decision Viterbi with zero initial and terminal states. It rejects more than **12 corrected coded bits**; sync, zero tail and both CRCs must pass either way.

### Clear frames: 18 or 21 bytes

| Hex nibbles (zero-based) | Meaning |
| --- | --- |
| 9 | Uninterpreted format nibble |
| 10 | Unknown |
| 11–12 | 8-bit hourly sequence |
| 13–16 | Unknown |
| 17, 22, 27 | Separate 4-bit flags, meanings unknown |
| 18–21, 23–26, 28–31 | Three 16-bit raw counters, newest first |
| 32 onward before CRC/tail | Additional unknown bytes in the 21-byte format |

Flags are **not part of the counters**. Adjacent differences are modulo **65536**; three slots recover **two hourly differences**. Sequence numbers wrap modulo **256**, with elapsed UTC time helping disambiguate long wraps. An inconsistent backwards sequence starts a new baseline rather than guessing missing usage. Today's observed total uses the local date of each estimated interval **end**, not a utility clock-hour bucket or midnight-to-midnight billing register difference.

### Encrypted frames: 24 bytes

Only the clear ID and RF diagnostics are extracted after validation. The opaque encrypted body is not treated as counters, logged as ciphertext, decrypted or key-searched. See [Hardware and antennas](Hardware-and-Antennas#technical-detail-transmitter-support) for the format support table.

## Limits and validation

The receiver captures only part of the wideband spread signal. Antenna quality, noise, collisions, USB loss, radio clock drift and CPU performance affect reception. Daily totals can be incomplete; counter resets are ambiguous; flag meanings remain unknown; modulo differences cannot distinguish multiple wraps. Missing usage stays missing. This is not billing-grade accuracy.

Generated tests create fake frames and filtered PN-modulated IQ using the project's encoder; they do not establish compatibility with every transmitter. Only [one Gladstone transmitter](Tested-Hardware) has field confirmation (18-byte clear format); 21-byte clear and 24-byte encrypted handling have generated tests only. See [docs/PROTOCOL.md](https://github.com/Spicynostalgia/ha-taggle/blob/main/docs/PROTOCOL.md) for exact generation, acquisition and validation details.
