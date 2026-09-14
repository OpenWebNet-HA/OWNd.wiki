# Overview

`DIM35` reports the **configuration properties of a Module/Object**.

Its interpretation depends on the Object previously identified through `DIM30`. The MH Catalogue then provides the schema required to translate each configuration index and raw value into a meaningful property.

The basic decoding model is:

```text id="hclg5x"
DIM30 → Module + Object
              │
              ▼
            DIM35
              │
              ▼
       Configuration index
              │
              ▼
       EN_CONF / EN_CONF_RANGE
              │
              ▼
       Configuration property
```

# `DIM35`

## Frame Structure

The observed read form is:

```text id="nm4k2z"
*#1001*WHERE*35#CONF_IDX#INTERNAL_SLOT*VALUE##
```

| Field | Meaning |
|---|---|
| `WHERE` | Device/address context |
| `35` | `DIM35` |
| `CONF_IDX` | Object-specific configuration index |
| `INTERNAL_SLOT` | Internal Module slot index |
| `VALUE` | Raw configured value |

For example:

```text id="yfjf38"
*#1001*0*35#0#3*33##
```

reports configuration index `0`, with value `33`, for internal slot `3`.

The meaning of index `0` cannot be determined from `DIM35` alone. The Object associated with internal slot `3` must first be resolved through `DIM30`.

# Object Context

Configuration indexes are **Object-local**.

The same `CONF_IDX` can represent different properties for different Objects. A useful conceptual key is therefore:

`OBJECT_ID + CONF_IDX`

The decoding sequence is:

1. Read `INTERNAL_SLOT` from `DIM35`.
2. Resolve that slot through `DIM30`.
3. Obtain its `OBJECT_ID`.
4. Resolve the Object through `EN_KEY_OBJECT`.
5. Find `EN_CONF` where `id_key_object = OBJECT_ID` and `idx = CONF_IDX`.
6. Interpret `VALUE` using the corresponding configuration definition and ranges.

Thus, `CONF_IDX` should never be interpreted globally.

# Catalogue Mapping

## Configuration Properties

`CONF_IDX` corresponds to `EN_CONF.idx` in the context of the selected Object.

The principal relationship is:

```text id="1ml31b"
EN_KEY_OBJECT
      │
      ▼
   EN_CONF
      │
      ▼
EN_CONF_RANGE
```

`EN_CONF` defines the property represented by an index, while `EN_CONF_RANGE` describes its allowed values or numeric range.

For example, for Object `128`, **Scenarios daylight and presence sensor**, the observed configuration includes:

| `CONF_IDX` | Property |
|---:|---|
| `10` | Hours |
| `11` | Minutes |
| `12` | Seconds |
| `20` | PIR sensitivity |
| `22` | Detection scheme |

A frame containing `CONF_IDX=20` therefore represents PIR sensitivity only because the Module has first been identified as Object `128`.

## Ranges and Enumerations

A raw `VALUE` may represent either a numeric value or an entry in an enumeration.

For Object `128`, PIR sensitivity uses:

| Raw value | Meaning |
|---:|---|
| `0` | Low |
| `1` | Medium |
| `2` | High |
| `3` | Maximum |

Therefore:

```text id="r8d4np"
DIM30 → Object 128
DIM35 → CONF_IDX 20, VALUE 1
```

decodes as:

**PIR sensitivity = Medium**.

See [[MHCatalogue Configuration Schema]] for the detailed database representation of ranges and enumerations.

# Firmware-Specific Configuration

The generic Object schema is not necessarily identical to the configuration exposed by every Device.

Firmware-specific filters can restrict:

- entire configuration properties;
- individual values within an enumeration;
- ranges available to a particular firmware.

The effective interpretation is therefore:

```text id="0n0o39"
Object schema
     +
Firmware support
     +
Configuration filters
     =
Effective configuration
```

For example, Object `128` defines ultrasonic sensitivity and several detection schemes generically, while the investigated `08CF44BF` firmware restricts the effective configuration to the capabilities exposed by that Device.

# Compound Properties

Some user-visible properties are encoded across several `DIM35` indexes.

## CEN Address

Object `406`, **Scheduled scenario PLUS**, stores its CEN number in two properties:

| `CONF_IDX` | Role |
|---:|---|
| `0` | Low byte |
| `1` | High byte |

The CEN number is reconstructed as:

`CEN = LOW + (HIGH << 8)`

For Device `007B269D`, internal slot `3` reports values corresponding to CEN `33`.

The same Object also uses indexes `2` and `3` for its upper and lower button configuration.

## Other Compound Values

Object `431`, **IR scenario control**, contains a Remote control ID distributed across several configuration indexes.

This demonstrates that a user-visible configuration property does not necessarily correspond one-to-one with a single `DIM35` frame.

The catalogue schema must therefore sometimes be interpreted as a group of related properties.

# Enabled Modules

`DIM35` configuration is observed for Modules reported by `DIM30` with `DISABLED=0`.

For example, Device `08CF44BF` reports:

```text id="nvfq36"
DIM30
slot 1 → Object 128 → DISABLED=0
```

and subsequently reports the `DIM35` properties for Object `128`.

Its disabled Modules (`DISABLED=1`) do not participate in the corresponding configuration reporting.

This provides a useful relationship between the two dimensions:

```text id="mru6by"
DIM30
  │
  ├── Object
  └── DISABLED
        │
        └── 0
             │
             ▼
           DIM35
```

The absence of `DIM35` alone should not be used to identify a disabled Module, since some Object types may use other configuration mechanisms.

# `DIM35` and `DIM32`

`DIM32` and `DIM35` describe different aspects of a Module.

| Dimension | Purpose |
|---|---|
| `DIM30` | Module, Object and enabled state |
| `DIM32` | Intrinsic Module/Object BUS address |
| `DIM35` | Object configuration properties |

For example, an actuator can have its own A/PL address reported by `DIM32`, while properties controlling its behavior are reported through `DIM35`.

Command Objects can instead contain destination addressing within their `DIM35` configuration.

Therefore an A/PL-like value appearing in `DIM35` should not automatically be interpreted as the Module's own address.

See [[Module Addressing and DIM32]].

# Write Form

`DIM35` has a corresponding observed write form:

```text id="n9d3e3"
*#1001*WHERE*#35#CONF_IDX#INTERNAL_SLOT*VALUE##
```

The structure closely mirrors the read form.

For example:

```text id="5mdxcm"
*#1001*0*#35#0#3*33##
```

writes value `33` to configuration index `0` of internal slot `3`.

Each observed configuration write is individually acknowledged.

# Configuration Programming

During programming, `#DIM35` is used after the Object has been assigned to the Module through `#DIM30`.

For Device `007B269D`, the observed sequence for internal slot `3` was:

```text id="6i28u1"
#DIM30 → Object 406

#DIM35 idx 0 → 33
#DIM35 idx 1 → 0
#DIM35 idx 2 → 5
#DIM35 idx 3 → 6
```

This corresponds to:

| Property | Value |
|---|---:|
| CEN low byte | `33` |
| CEN high byte | `0` |
| Upper button | `5` |
| Lower button | `6` |

The reconstructed configuration is therefore CEN `33`, upper button `5`, lower button `6`.

The general programming model is:

```text id="1cwehz"
#DIM30
   │
   ▼
Assign Object
   │
   ▼
#DIM35
   │
   ▼
Write Object properties
```

See [[Diagnostic Device Programming]].

# Relationship with Configuration Reading

`DIM35` responses occur during the configuration-reading phase following the Device interview.

The observed high-level sequence is:

```text id="0xjzc9"
Device interview
      │
      ▼
DIM30 / DIM32
      │
      ▼
WHAT4
      │
      ▼
DIM38 request
      │
      ▼
DIM35 configuration
      │
      ▼
WHAT6
```

`DIM38` appears to request the configuration-reading phase, while `WHAT6` marks its completion.

See [[Diagnostic Configuration Reading]].

# Summary

`DIM35` is the primary diagnostic mechanism for serializing the configuration properties of a Module/Object.

Its interpretation requires three contexts:

```text id="5hycxz"
INTERNAL_SLOT
      │
      ▼
    DIM30
      │
      ▼
   OBJECT_ID
      │
      ▼
CONF_IDX → EN_CONF.idx
      │
      ▼
    VALUE
      │
      ▼
EN_CONF_RANGE / filters
      │
      ▼
User-visible configuration
```

The central mapping is:

`DIM35.CONF_IDX` ↔ `EN_CONF.idx`

but this mapping is meaningful only within the context of the Object assigned to that Module.

The corresponding `#DIM35` form provides the write mechanism for programming the same Object properties.

# See Also

- [[Device Modules and DIM30]]
- [[Module Addressing and DIM32]]
- [[Objects]]
- [[MHCatalogue Configuration Schema]]
- [[Diagnostic Configuration Reading]]
- [[Diagnostic Device Programming]]
- [[Diagnostic DIM Reference]]
- [[MHCatalogue Database]]