# libphext-zed

libphext implemented in the Zed programming language.

A member of the libphext family, alongside libphext-rs — the
reference implementation. This port brings the phext library
to the Zed language (the reactive dataflow language of
wbic16/zed), where Ultima's software layer is implemented.

## What it must implement

- The scroll model and 9D coordinates: a phext is a library
  of scrolls, every scroll addressed by a coordinate, all
  carried in a single file.
- The canonical binary scroll format (phext-binary:1:base64
  header + RFC 4648 base64 body), so arbitrary bytes —
  including user ROMs imported into Ultima — round-trip
  byte-exact.
- Byte-exact parity discipline against libphext-rs: same
  inputs, same bytes out, verified against the reference
  implementation's test vectors.

## Role

The runtime foundation under Ultima's software layer: every
Zed-language component of Ultima that reads or writes a
phext goes through this library. (Ratified 2026-12-01; see
ULTIMA-INTEGRATION.md in wbic16/time-computer.)

## Status

Spun up EE 1855, 2026-12-01. Repo seeded and standing;
**the port has not yet started** — no library code yet.

## Branches

`exo` is the branch of record. `main` is retained as the seed branch.

Copyright (c) 2026 Phext, Inc. MIT licensed — see LICENSE.
