# Overview

A MyHOME Device can expose one or more logical **Modules**. Each Module represents a functional unit within the physical Device and is associated with an **Object** describing its function.

In the diagnostic protocol, this structure is primarily exposed through `DIM30`:

```text
Device
  │
  ├── Module ──► Object
  ├── Module ──► Object
  └── Module ──► Object
```

The MH Catalogue describes the corresponding structure primarily through `EN_SLOTS`, `EN_KEY_OBJECT`, and firmware-specific Object associations.

# `DIM30`

## Frame Structure

The observed read form is:

```text
*#1001*WHERE*30*INTERNAL_SLOT*OBJECT_ID*DISABLED##
```

| Field | Meaning |
|---|---|
| `WHERE` | Device/address context |
| `30` | `DIM30` |
| `INTERNAL_SLOT` | Internal Module slot index |
| `OBJECT_ID` | Object associated with the Module |
| `DISABLED` | Whether the Module is disabled |

The observed values of `DISABLED` are:

| Value | Meaning |
|---:|---|
| `0` | Module is enabled |
| `1` | Module is disabled |

`DISABLED` is a reverse-engineered field name rather than a known official OpenWebNet name.

For example:

```text
*#1001*0015*30*1*164*0##
```

indicates that internal slot `1` contains Object `164`, **Scenarios daylight sensor**, and is enabled.

## Enabled State

The interpretation of `DISABLED` is supported by the available captures and their corresponding MyHOME Suite configurations.
Across the broader captures, enabled Modules consistently participate in subsequent configuration reporting, while disabled Modules do not.

# Module Enumeration

During a Device interview, the Device normally sends one `DIM30` frame for each exposed internal Module slot.

A Device can therefore report both enabled and disabled Modules:

```text
slot 1 → Object 6   → enabled
slot 2 → Object 6   → enabled
slot 3 → Object 400 → enabled
slot 4 → Object 500 → disabled
```

`DIM30` consequently provides three important pieces of information:

1. which internal Module slots exist;
2. which Object is associated with each slot;
3. whether each Module is enabled or disabled.

# Internal Slots and GUI Modules

`INTERNAL_SLOT` is a protocol-level index and should not automatically be interpreted as the Module number displayed by MyHOME Suite.

Device `007B269D` provides an example:

| Internal slot | State | MyHOME Suite |
|---:|---|---|
| `1` | Disabled | Module 1 |
| `2` | Disabled | Not separately displayed |
| `3` | Enabled | Module 2 |
| `4` | Enabled | Module 3 |

Therefore:

> **Internal slot index and MyHOME Suite Module number are related but are not necessarily numerically identical.**

This documentation uses **Module** for the logical unit presented to the user and **internal slot** specifically for the numeric protocol/database index.

# Object Association

## Object Identification

`OBJECT_ID` identifies the logical function associated with the Module and maps to `EN_KEY_OBJECT`.

Examples include:

| Object ID | Object |
|---:|---|
| `6` | Light actuator |
| `8` | Dimmer actuator |
| `128` | Scenarios daylight and presence sensor |
| `164` | Scenarios daylight sensor |
| `218` | Shutter actuator |
| `400` | Light control |
| `406` | Scheduled scenario PLUS |
| `431` | IR scenario control |

The basic decoding path is:

```text
DIM30
  │
  ├── INTERNAL_SLOT ──► Module
  ├── OBJECT_ID ──────► EN_KEY_OBJECT ──► Object
  └── DISABLED ───────► Module enabled state
```

Once the Object is identified, its configuration schema can be resolved through `EN_CONF`.

## Disabled Modules

A disabled Module can still report an `OBJECT_ID`.

For example, Device `08CF44BF` reports Object `431`, **IR scenario control**, for its disabled Modules.

Thus:

> `OBJECT_ID` identifies the function associated with or available for the Module, while `DISABLED` determines whether that Module is currently enabled.

An Object appearing with `DISABLED=1` should therefore not be interpreted as an active function.

# Device Module Structures

## Single-Function Devices

Device `004FBEC8`, **Shutter actuator bus**, exposes an enabled Object `218`:

```text
Device 004FBEC8
  │
  └── Module 1
        └── Object 218
            Shutter actuator
```

Its intrinsic A/PL address is subsequently reported through `DIM32`.

## Mixed-Function Devices

Some physical Devices combine several kinds of Modules.

Device `00C58E91`, for example, exposes actuator and command functions:

```text
Device
  │
  ├── Light actuator
  ├── Light actuator
  ├── Light control
  └── Disabled Module
```

`DIM30` makes these independent logical functions visible even though they belong to a single physical Device.

## Multi-Module Devices

Device `08CF44BF`, **IP55 PIR wall mounted sensor, long range**, exposes 17 internal slots.

Its first Module can implement sensor Objects such as Object `164` or Object `128`. Internal slots 2–17 support Object `431`, **IR scenario control**, and are reported with `DISABLED=1` while disabled in MyHOME Suite.

This demonstrates that `DIM30` describes the logical Module capacity of a Device, including Modules that are currently disabled.

# Relationship with Other Dimensions

## `DIM32` — Intrinsic Address

`DIM30` identifies **what a Module is**, while `DIM32` can report the Module/Object's own configured BUS address when that function possesses one.

For example:

```text
DIM30
slot 1 → Object 218

DIM32
slot 1 → 11
```

This describes a Shutter actuator Module whose intrinsic address is A=1, PL=1.

Not every Object possesses such an intrinsic address. Command Objects can instead contain destination addressing as part of their configuration.

See [[Module Addressing and DIM32]].

## `DIM35` — Configuration

`DIM30` provides the Object context required to interpret `DIM35`.

A `DIM35` frame has the observed structure:

```text
*#1001*WHERE*35#CONF_IDX#INTERNAL_SLOT*VALUE##
```

The decoding path is:

```text
DIM35 INTERNAL_SLOT
        │
        ▼
      DIM30
        │
        ▼
     OBJECT_ID
        │
        ▼
  EN_KEY_OBJECT
        │
        ▼
EN_CONF.idx = CONF_IDX
        │
        ▼
Configuration property
```

The same `CONF_IDX` can represent different properties for different Objects, making the `DIM30` Object association essential to configuration decoding.

Enabled Modules (`DISABLED=0`) are the Modules observed participating in subsequent configuration reporting.

# Object Assignment with `#DIM30`

`DIM30` also has an observed write form:

```text
*#1001*WHERE*#30*INTERNAL_SLOT*OBJECT_ID##
```

For example:

```text
*#1001*0*#30*3*406##
```

assigns Object `406`, **Scheduled scenario PLUS**, to internal slot `3`.

A configuration push for Device `007B269D` shows the sequence:

```text
#DIM30 → assign Object 406 to slot 3
#DIM35 → configure its properties
WHAT4
WHAT52

#DIM30 → assign Object 406 to slot 4
#DIM35 → configure its properties
WHAT4
WHAT52
```

This establishes the following read/write symmetry:

| Operation | Mechanism |
|---|---|
| Read Module/Object/enabled state | `DIM30` |
| Assign Object | `#DIM30` |
| Read Object properties | `DIM35` |
| Write Object properties | `#DIM35` |

`DISABLED` is present in the observed `DIM30` read form but is not supplied in the observed `#DIM30` Object-assignment frame.

# Relationship with the Catalogue

The catalogue and protocol models align as follows:

```text
Device
  │
  ▼
Firmware
  │
  ▼
EN_SLOTS
  │
  ▼
Module / internal slot
  │
  ▼
DIM30
  │
  ├── OBJECT_ID ──► EN_KEY_OBJECT
  └── DISABLED ───► Module enabled state
```

For configurable Modules, Virgin Object relationships and firmware support determine which Objects can validly be assigned.

See [[Virgin Objects]].

# Summary

`DIM30` describes the logical Module structure of a Device using three principal attributes:

```text
INTERNAL_SLOT + OBJECT_ID + DISABLED
```

| Field | Question |
|---|---|
| `INTERNAL_SLOT` | Which Module? |
| `OBJECT_ID` | Which function? |
| `DISABLED` | Is the Module disabled? |

It provides the foundation for interpreting subsequent Module-level information:

```text
DIM30
  │
  ▼
Module + Object + enabled state
  │
  ├── DIM32 ──► intrinsic address
  └── DIM35 ──► configuration
```

Its write counterpart, `#DIM30`, assigns an Object to an internal Module slot during Device programming.

# See Also

- [[Objects]]
- [[Virgin Objects]]
- [[Module Addressing and DIM32]]
- [[Diagnostic Device Interview]]
- [[Diagnostic Configuration Reading]]
- [[DIM35 - Module Configuration]]
- [[Diagnostic Device Programming]]
- [[MHCatalogue Object Model]]
- [[MH Catalogue Database]]