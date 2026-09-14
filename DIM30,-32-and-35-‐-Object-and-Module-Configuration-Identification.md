# Overview

The live diagnostic data reported by a Device can be combined with the `MHCatalogue` database to reconstruct its **configured Modules, Objects, addresses, configuration attributes, and values**.

Three dimensions are central to this process:

| Dimension | Role |
|---|---|
| `DIM30` | Identifies the Object associated with each internal Module slot and its enabled state |
| `DIM32` | Reports the intrinsic BUS address of a Module/Object, where applicable |
| `DIM35` | Reports the configured attributes and raw values of the Object |

Although this page focuses on `DIM32` and `DIM35`, `DIM30` provides the essential link between a live internal slot and its configured Object.

The complete resolution model is:

```text id="mcid01"
Live Device
    │
    ▼
DIM30
    │
    ├── INTERNAL_SLOT
    ├── OBJECT_ID
    └── DISABLED
             │
             ▼
        EN_KEY_OBJECT
             │
       ┌─────┴─────┐
       │           │
     DIM32        DIM35
       │           │
       ▼           ▼
Intrinsic       EN_CONF
BUS address        │
                   ▼
             EN_CONF_RANGE
                   │
                   ▼
          Configuration filters
                   │
                   ▼
       Human-readable configuration
```

This allows raw diagnostic frames to be transformed into a representation close to that shown by MyHOME Suite.

# Required Live Data

A useful Device interview provides three types of Module-level information.

## `DIM30` - Module and Object

The observed form is:

```text id="mcid02"
*#1001*WHERE*30*INTERNAL_SLOT*OBJECT_ID*DISABLED##
```

For example:

```text id="mcid03"
*#1001*0015*30*1*128*0##
```

This gives:

```text id="mcid04"
Internal slot = 1
Object ID     = 128
Disabled      = 0
```

The Module is therefore enabled and currently associated with Object `128`.

## `DIM32` - Intrinsic Module Address

Where the Object possesses an intrinsic BUS address, the Device can report:

```text id="mcid05"
*#1001*WHERE*32#INTERNAL_SLOT*1*CONFIGURED_WHERE##
```

For example:

```text id="mcid06"
*#1001*0015*32#1*1*0015##
```

This associates internal slot `1` with intrinsic configured address:

```text id="mcid07"
A  = 0
PL = 15
```

## `DIM35` - Configuration Attributes

Object configuration is reported as:

```text id="mcid08"
*#1001*WHERE*35#CONF_IDX#INTERNAL_SLOT*VALUE##
```

For example:

```text id="mcid09"
*#1001*0015*35#20#1*1##
```

This gives:

```text id="mcid10"
Configuration index = 20
Internal slot       = 1
Raw value           = 1
```

The meaning of `CONF_IDX=20` cannot be determined safely until the Object associated with internal slot `1` has been resolved.

# Step 1 - Identify the Configured Object

The starting point is `DIM30`.

Consider:

```text id="mcid11"
*#1001*0015*30*1*128*0##
```

The important fields are:

```text id="mcid12"
INTERNAL_SLOT = 1
OBJECT_ID     = 128
DISABLED      = 0
```

`OBJECT_ID` maps directly to:

```text id="mcid13"
EN_KEY_OBJECT.id_key_object
```

The catalogue lookup is therefore conceptually:

```sql id="mcid14"
SELECT *
FROM EN_KEY_OBJECT
WHERE id_key_object = 128;
```

This resolves Object `128` as:

```text id="mcid15"
Scenarios daylight and presence sensor
```

The live Module can therefore be represented as:

```text id="mcid16"
Internal slot 1
    │
    ▼
Object 128
    │
    ▼
Scenarios daylight and presence sensor
```

This Object context is essential for interpreting the subsequent `DIM35` frames.

# Step 2 - Determine Whether the Module Is Enabled

The final `DIM30` field reports the Module enabled state:

```text id="mcid17"
DISABLED = 0 → Module enabled
DISABLED = 1 → Module disabled
```

For:

```text id="mcid18"
*#1001*0015*30*1*128*0##
```

the Module is enabled.

A Device can also report disabled Modules with an associated Object ID:

```text id="mcid19"
*#1001*0015*30*2*431*1##
```

This means that internal slot `2` is associated with Object `431`, **IR scenario control**, but the Module is currently disabled.

The Object ID therefore describes the function associated with the slot, while `DISABLED` describes its current enabled state.

# Step 3 - Resolve the Intrinsic Module Address

If the enabled Object possesses its own A/PL address, `DIM32` can report it.

For the previous Module:

```text id="mcid20"
*#1001*0015*32#1*1*0015##
```

The internal slot is again `1`, allowing the frame to be associated with the same Module identified through `DIM30`.

The resulting model is:

```text id="mcid21"
Internal slot 1
      │
      ├── Object 128
      │     Scenarios daylight and presence sensor
      │
      └── DIM32
             │
             ▼
           A=0
           PL=15
```

The Module can therefore be described as:

```text id="mcid22"
Module:
  Object: Scenarios daylight and presence sensor
  Address: A=0, PL=15
```

Not every Object reports `DIM32`.

Absence of `DIM32` does not imply that the Module is disabled or unconfigured. Some Objects do not possess an intrinsic A/PL address.

See [[Module Addressing and DIM32]].

# Step 4 - Associate `DIM35` with the Module

Each `DIM35` frame contains the internal slot:

```text id="mcid23"
*#1001*WHERE*35#CONF_IDX#INTERNAL_SLOT*VALUE##
```

This allows configuration frames to be grouped by Module.

For example:

```text id="mcid24"
DIM30:
slot 1 → Object 128

DIM35:
idx 10, slot 1 → 0
idx 11, slot 1 → 0
idx 12, slot 1 → 0
idx 20, slot 1 → 1
idx 22, slot 1 → 1
```

The first decoding step is therefore:

```text id="mcid25"
DIM35.INTERNAL_SLOT
        │
        ▼
DIM30.INTERNAL_SLOT
        │
        ▼
     OBJECT_ID
```

For all of these frames:

```text id="mcid26"
INTERNAL_SLOT = 1
OBJECT_ID     = 128
```

The configuration values must therefore be interpreted using the configuration schema of Object `128`.

# Step 5 - Resolve the Configuration Attribute

Within an Object, the `DIM35` `CONF_IDX` corresponds to:

```text id="mcid27"
EN_CONF.idx
```

The lookup requires both the Object ID and configuration index.

Conceptually:

```sql id="mcid28"
SELECT *
FROM EN_CONF
WHERE id_key_object = 128
  AND idx = 20;
```

This resolves:

```text id="mcid29"
Object   = 128
CONF_IDX = 20
Property = PIR sensitivity
```

The important point is that `idx=20` alone is insufficient.

The actual lookup key is effectively:

```text id="mcid30"
OBJECT_ID + CONF_IDX
```

because configuration indexes are local to each Object.

# Step 6 - Resolve the Configuration Value

Once the configuration property is known, the raw `DIM35` value can be interpreted using the property's catalogue range.

For Object `128`, configuration index `20` is PIR sensitivity.

Its enumeration is:

| Raw value | Meaning |
|---:|---|
| `0` | Low |
| `1` | Medium |
| `2` | High |
| `3` | Maximum |

The live frame:

```text id="mcid31"
*#1001*0015*35#20#1*1##
```

can therefore be decoded as:

```text id="mcid32"
Internal slot: 1
Object:        Scenarios daylight and presence sensor
Property:      PIR sensitivity
Raw value:     1
Value:         Medium
```

The catalogue path is:

```text id="mcid33"
DIM35.VALUE
     │
     ▼
EN_CONF
     │
     ▼
EN_CONF_RANGE
     │
     ▼
Human-readable value
```

# Step 7 - Apply Configuration Filters

The generic `EN_CONF` and `EN_CONF_RANGE` definitions can contain properties or values that are not available on every Device firmware.

The effective schema must therefore take firmware-specific filters into account:

```text id="mcid34"
Generic Object schema
        │
        ▼
EN_CONF / EN_CONF_RANGE
        │
        ▼
Firmware context
        │
        ▼
EN_FILTER / EN_FILTER_RANGE
        │
        ▼
Effective configuration schema
```

For Object `128`, the generic detection-scheme property contains several possible values:

| Raw value | Generic meaning |
|---:|---|
| `1` | PIR only |
| `2` | US only |
| `3` | PIR and US |
| `4` | PIR or US |

For the investigated `08CF44BF` firmware, the effective configuration restricts this property to **PIR only**.

Thus:

```text id="mcid35"
DIM35 idx 22 = 1
```

resolves to:

```text id="mcid36"
Detection scheme = PIR only
```

and the catalogue filtering explains why MyHOME Suite does not offer the other generic values.

See [[Configuration Filters]].

# Complete Example - `08CF44BF`

Consider Device `08CF44BF`, configured with Object `128`.

The relevant live data is:

```text id="mcid37"
DIM30
slot 1 → Object 128 → DISABLED=0

DIM32
slot 1 → 0015

DIM35
idx 10, slot 1 → 0
idx 11, slot 1 → 0
idx 12, slot 1 → 0
idx 20, slot 1 → 1
idx 22, slot 1 → 1
```

## Object Identification

`DIM30` gives:

```text id="mcid38"
OBJECT_ID = 128
```

which resolves through `EN_KEY_OBJECT` to:

```text id="mcid39"
Scenarios daylight and presence sensor
```

## Address Identification

`DIM32` gives:

```text id="mcid40"
CONFIGURED_WHERE = 0015
```

which corresponds to:

```text id="mcid41"
A  = 0
PL = 15
```

## Configuration Identification

Using Object `128` as context, the `DIM35` indexes resolve to:

| `CONF_IDX` | Attribute | Raw value | Decoded value |
|---:|---|---:|---|
| `10` | Hours | `0` | `0` |
| `11` | Minutes | `0` | `0` |
| `12` | Seconds | `0` | `0` |
| `20` | PIR sensitivity | `1` | Medium |
| `22` | Detection scheme | `1` | PIR only |

The resulting live configuration can therefore be represented as:

```text id="mcid42"
Module
  Internal slot: 1
  Enabled: Yes

  Object:
    Scenarios daylight and presence sensor

  Address:
    A=0
    PL=15

  Configuration:
    Hours: 0
    Minutes: 0
    Seconds: 0
    PIR sensitivity: Medium
    Detection scheme: PIR only
```

This corresponds closely to the configuration presented by MyHOME Suite.

# Example - Shutter Actuator

The same process applies to other Object types.

Consider Device `004FBEC8`.

Its live data identifies:

```text id="mcid43"
DIM30
slot 1 → Object 218 → DISABLED=0

DIM32
slot 1 → 11
```

Object `218` resolves through `EN_KEY_OBJECT` to:

```text id="mcid44"
Shutter actuator
```

and `DIM32` gives:

```text id="mcid45"
A=1
PL=1
```

The Object `218` configuration schema includes indexes such as:

| `CONF_IDX` | Attribute |
|---:|---|
| `0` | Modality |
| `1` | Shutter type |
| `6` | Local button modality |
| `8` | Preset number |
| `16`–`25` | Preset positions P1–P10 |
| `240`–`249` | Groups G1–G10 |

Consequently, the `DIM35` frames for internal slot `1` can be decoded using the Object `218` schema.

The result reconstructs configuration such as:

```text id="mcid46"
Object:
  Shutter actuator

Address:
  A=1
  PL=1

Configuration:
  Modality: Master standard mode
  Motor type: Standard
  Local button modality: Bistable control
  Preset: 1
  P1: 10
  P2: 20
  ...
  P9: 90
  P10: 100
  Groups: 1, 3
```

Catalogue filtering additionally explains why P10 is not user-modifiable and why only presets 1 through 9 are selectable.

# Example - Multiple Modules

A physical Device can expose several configured Objects.

The decoding must therefore be performed independently for each internal slot.

Conceptually:

```text id="mcid47"
Physical Device
      │
      ├── internal slot 1
      │      │
      │      ├── DIM30 → Object A
      │      ├── DIM32 → Address A
      │      └── DIM35 → Configuration A
      │
      ├── internal slot 2
      │      │
      │      ├── DIM30 → Object B
      │      ├── DIM32 → Address B
      │      └── DIM35 → Configuration B
      │
      └── internal slot N
             │
             ├── DIM30 → Object N
             ├── DIM32 → Address N, if applicable
             └── DIM35 → Configuration N
```

The internal slot is therefore the principal live-data key for reconstructing the Module structure during an interview.

# Objects Without `DIM32`

Some configured Objects report `DIM35` without reporting `DIM32`.

Command Objects provide an important example.

Object `400`, **Light control**, can contain an A/PL destination in its configuration rather than possessing an intrinsic Module address reported by `DIM32`.

The model can therefore be:

```text id="mcid48"
DIM30
  │
  ▼
Object 400
  │
  ├── no DIM32
  │
  └── DIM35
         │
         ▼
  Destination addressing
```

This must be distinguished from:

```text id="mcid49"
DIM30
  │
  ▼
Actuator Object
  │
  ├── DIM32 → own address
  │
  └── DIM35 → behavioral configuration
```

The absence of `DIM32` is therefore not an error and does not prevent the Object or its configuration from being identified.

# Compound Configuration Attributes

A user-visible property does not always correspond to one `DIM35` index.

Some properties are assembled from several raw configuration attributes.

## CEN Number

For Object `406`, **Scheduled scenario PLUS**:

| `CONF_IDX` | Role |
|---:|---|
| `0` | CEN low byte |
| `1` | CEN high byte |
| `2` | Upper button |
| `3` | Lower button |

The CEN number is reconstructed as:

```text id="mcid50"
CEN = LOW + (HIGH << 8)
```

For:

```text id="mcid51"
idx 0 → 33
idx 1 → 0
idx 2 → 5
idx 3 → 6
```

the decoded configuration is:

```text id="mcid52"
CEN number:   33
Upper button: 5
Lower button: 6
```

This demonstrates that decoding sometimes requires understanding relationships between several `EN_CONF` properties rather than translating each frame independently.

# Practical Resolution Algorithm

A practical decoder can process the live data in the following order.

## 1. Build the Module Map

Collect all `DIM30` frames:

```text id="mcid53"
INTERNAL_SLOT
      │
      ├── OBJECT_ID
      └── DISABLED
```

Resolve each `OBJECT_ID` through `EN_KEY_OBJECT`.

## 2. Add Intrinsic Addresses

Collect `DIM32` frames and associate them by `INTERNAL_SLOT`.

Where present:

```text id="mcid54"
INTERNAL_SLOT
      │
      ▼
CONFIGURED_WHERE
      │
      ▼
Intrinsic Module address
```

## 3. Group Configuration Frames

Group all `DIM35` frames by:

```text id="mcid55"
INTERNAL_SLOT
```

Use the corresponding `DIM30` record to determine the Object.

## 4. Resolve Configuration Indexes

For every `DIM35` frame:

```text id="mcid56"
OBJECT_ID
    +
CONF_IDX
    │
    ▼
EN_CONF
    │
    ▼
Configuration attribute
```

## 5. Decode Values

Use `EN_CONF_RANGE` to translate the raw value into:

- an enumeration;
- a numeric range;
- or another catalogue-defined representation.

## 6. Apply Firmware Filters

Use the Device/firmware context to remove properties and values excluded by:

```text id="mcid57"
EN_FILTER
EN_FILTER_RANGE
```

## 7. Reconstruct Compound Properties

Where several indexes represent one logical setting, combine them according to the Object's configuration model.

The final result is a structured representation of the live Device configuration.

# Complete Resolution Model

The complete relationship between the live protocol and the MHCatalogue can be represented as:

```text id="mcid58"
                     Live Device
                         │
                         ▼
                       DIM30
                         │
              ┌──────────┼──────────┐
              │          │          │
        INTERNAL_SLOT OBJECT_ID  DISABLED
              │          │
              │          ▼
              │    EN_KEY_OBJECT
              │          │
              │          ▼
              │     Object name
              │
       ┌──────┴───────────┐
       │                  │
       ▼                  ▼
     DIM32              DIM35
       │                  │
       │            CONF_IDX + VALUE
       │                  │
       ▼                  ▼
Intrinsic address       EN_CONF
                          │
                          ▼
                    EN_CONF_RANGE
                          │
                          ▼
                 Firmware filters
                          │
                          ▼
                 Decoded attributes
       │                  │
       └─────────┬────────┘
                 ▼
        Configured Module
```

For each enabled Module, the resulting representation can contain:

```text id="mcid59"
Module
  Internal slot
  Enabled state
  Object
  Intrinsic address, if applicable
  Configuration attributes
  Decoded values
```

# Relationship with Device Identity

`DIM1` and the Module/configuration dimensions operate at complementary levels.

`DIM1` resolves the physical Device against the commercial catalogue:

```text id="mcid60"
DIM1
  │
  ▼
Device model
  │
  ▼
Brand [Collection] SKU(s)
```

`DIM30`, `DIM32`, and `DIM35` resolve the live logical configuration:

```text id="mcid61"
DIM30
  │
  ▼
Configured Object(s)
  │
  ├── DIM32 → intrinsic address
  │
  └── DIM35 → attributes and values
```

Together they provide a much more complete identification:

```text id="mcid62"
DIM1
  │
  ▼
Physical Device
Brand [Collection] SKU(s)
  │
  ▼
DIM30
  │
  ▼
Configured Modules / Objects
  │
  ├── DIM32
  │     └── Intrinsic BUS address
  │
  └── DIM35
        └── Configuration attributes and values
```

This allows live diagnostic traffic to be transformed from raw OpenWebNet frames into a catalogue-backed representation of the physical Device and its current logical configuration.

# Summary

The practical decoding process is:

```text id="mcid63"
DIM30.INTERNAL_SLOT
        │
        ▼
DIM30.OBJECT_ID
        │
        ▼
EN_KEY_OBJECT
        │
        ▼
Configured Object
        │
   ┌────┴────┐
   │         │
 DIM32     DIM35
   │         │
   ▼         ▼
Address   CONF_IDX
             │
             ▼
          EN_CONF
             │
             ▼
       EN_CONF_RANGE
             │
             ▼
          Filters
             │
             ▼
     Attribute + Value
```

The essential rules are:

1. Use `DIM30` to identify the Object associated with each internal Module slot.
2. Resolve `OBJECT_ID` through `EN_KEY_OBJECT`.
3. Use `DIM32`, where present, to obtain the Module/Object's intrinsic BUS address.
4. Associate `DIM35` frames with the Module through `INTERNAL_SLOT`.
5. Interpret `CONF_IDX` as `EN_CONF.idx` **within the context of the resolved Object**.
6. Use `EN_CONF_RANGE` to decode raw values.
7. Apply firmware-specific configuration filters.
8. Reconstruct compound properties where several indexes form one logical configuration value.

Combined with `DIM1` Device identification, this provides the principal path from **live diagnostic data** to a human-readable representation of the Device and its configured functions.

# See Also

- [[DIM1 ‐ Device Identity]]
- [[Device Modules and DIM30]]
- [[Module Addressing and DIM32]]
- [[Module Configuration and DIM35]]
- [[Configuration Filters]]
- [[Objects]]
- [[Virgin Objects]]
- [[Diagnostic Device Interview]]
- [[Diagnostic Configuration Reading]]
- [[Diagnostic DIM Reference]]
- [[MHCatalogue Database]]
- [[MHCatalogue Configuration Schema]]
- [[Diagnostic Protocol Reverse Engineering]]