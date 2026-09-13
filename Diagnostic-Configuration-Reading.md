# Overview

**Diagnostic Configuration Reading** is the phase in which MyHOME Suite retrieves the configuration of the Modules and Objects exposed by a Device.

It normally follows the initial [[Diagnostic Device Interview]], which has already established:

* the physical Device;
* its firmware;
* its hardware ID;
* the Modules exposed by the Device;
* the Object associated with each Module;
* intrinsic Module addresses, where applicable.

Configuration reading then answers a different question:

> **How is each Object configured?**

At a high level:

```text id="dcr001"
Device Interview
      │
      ▼
Device identified
      │
      ▼
Modules enumerated
      │
      ▼
Objects identified
      │
      ▼
Configuration request
      │
      ▼
Configuration values
      │
      ▼
Interpret using Object schema
```

The best-understood implementation is currently the Automation Diagnostic domain, `WHO1001`.

The public OpenWebNet documentation identifies `WHO1001` as the Automation diagnostic domain, but does not document the detailed DIM35 configuration mechanism described here.

## Relationship with the Device Interview

Configuration reading should be considered a continuation of the Device interview rather than part of Device discovery.

The initial interview establishes the structure of the Device:

```text id="dcr002"
Device
  │
  ├── identity
  ├── firmware
  ├── diagnostics
  │
  └── Modules
        │
        └── Objects
```

Configuration reading then fills in the properties associated with those Objects:

```text id="dcr003"
Device
  │
  └── Module
        │
        └── Object
              │
              ├── Property = Value
              ├── Property = Value
              └── Property = Value
```

This distinction is important because a configuration value generally cannot be interpreted correctly without first knowing **which Object is assigned to the Module**.

# Configuration-Read Sequence

Under `WHO1001`, the observed sequence can be divided into three phases:

```text id="dcr004"
DEVICE / MODULE DESCRIPTION
          │
          ▼
   Configuration request
          │
          ▼
   Configuration response
          │
          ▼
    Read completion
```

## Configuration Request

After the initial Device and Module description, MyHOME Suite sends:

```text id="dcr005"
*#1001*0*38#0##
```

This request has consistently been observed at the transition into detailed configuration reading.

It is therefore currently interpreted as a **configuration-read request**.

The exact formal definition of `DIM38` is not known, but its role in the observed state machine is strong.

## Configuration Response

The Device subsequently reports configuration information for its Modules.

For many Objects, this is carried by `DIM35`.

Other Object-specific dimensions can also occur. For example, `DIM310` has been observed in a small number of interviews.

The configuration response should therefore not be assumed to consist exclusively of `DIM35`.

## Read Completion

At the end of the configuration-reading sequence, `WHO1001` interviews commonly contain:

```text id="dcr007"
*1001*6*0##
```

Capture behavior strongly associates `WHAT6` with completion of the configuration-reading phase.

The resulting high-level sequence is:

```text id="dcr008"
DIM30 / DIM32
      │
      ▼
*1001*4*0##
      │
      ▼
*#1001*0*38#0##
      │
      ▼
DIM35 / object-specific data
      │
      ▼
*1001*6*0##
```

`WHAT4` appears at the boundary preceding configuration reading, although programming captures demonstrate that its meaning is broader than simply "Device description complete."

See [[Diagnostic WHAT Reference]].

# DIM35 Configuration

`DIM35` is the principal configuration representation currently understood for `WHO1001` Objects.

## Frame Structure

The observed read form is:

```text id="dcr009"
*#1001*WHERE*35#CONF_IDX#INTERNAL_SLOT*VALUE##
```

The important fields are:

| Field           | Meaning                               |
| --------------- | ------------------------------------- |
| `WHERE`         | Diagnostic response context           |
| `35`            | Configuration dimension               |
| `CONF_IDX`      | Configuration-property index          |
| `INTERNAL_SLOT` | Internal index identifying the Module |
| `VALUE`         | Current configured value              |

The conceptual structure is therefore:

```text id="dcr010"
DIM35
  │
  ├── Which Module?
  │       └── INTERNAL_SLOT
  │
  ├── Which property?
  │       └── CONF_IDX
  │
  └── What value?
          └── VALUE
```

## Internal Slot

The `INTERNAL_SLOT` field associates the configuration value with a Module previously described through `DIM30`.

For example:

```text id="dcr011"
DIM30
internal slot 3
      │
      ▼
Object 406
```

means that a subsequent `DIM35` frame containing `#3` as its internal-slot field belongs to that Module/Object context.

The internal slot is a **protocol index** and should not automatically be interpreted as the Module number displayed in the MyHOME Suite GUI.

See [[Device Modules and DIM30]].

## Configuration Index

`CONF_IDX` identifies a property within the configuration schema of the Object.

A major database correlation is:

```text id="dcr013"
DIM35 CONF_IDX
       │
       ▼
EN_CONF.idx
```

The meaning of a configuration index therefore depends on the Object.

For example: `idx = 2` does not have one universal protocol meaning.

Instead:

```text id="dcr015"
Object A + idx 2 → Property X

Object B + idx 2 → Property Y
```

The Object must therefore be known before `CONF_IDX` can be decoded.

# Decoding a DIM35 Frame

A DIM35 frame is interpreted through a chain of relationships.

## Step 1 - Identify the Module

Take:

```text id="dcr016"
INTERNAL_SLOT
```

and find the corresponding Module reported by DIM30.

## Step 2 - Identify the Object

DIM30 provides the Object associated with that Module:

```text id="dcr017"
INTERNAL_SLOT
      │
      ▼
    DIM30
      │
      ▼
  OBJECT_ID
```

## Step 3 - Find the Object Definition

The Object ID can then be resolved against the catalogue:

```text id="dcr018"
OBJECT_ID
    │
    ▼
EN_KEY_OBJECT
```

This determines the function represented by the Module.

## Step 4 - Resolve the Configuration Property

The `DIM35` `CONF_IDX` is then resolved in the context of that Object:

```text id="dcr019"
OBJECT_ID + CONF_IDX
          │
          ▼
        EN_CONF
```

In practical terms:

```text id="dcr020"
EN_CONF
WHERE id_key_object = OBJECT_ID
  AND idx = CONF_IDX
```

identifies the configuration property.

## Step 5 - Interpret the Value

The raw `DIM35` `VALUE` can then be interpreted according to the property definition.

Depending on the property, the value may represent:

* an integer;
* a Boolean choice;
* an enumeration;
* an address component;
* a timing value;
* a percentage;
* a button number;
* a scenario number;
* another Object-specific setting.

For enumerated or restricted values, additional catalogue tables are required.

The complete decoding chain is therefore:

```text id="dcr021"
DIM35
  │
  ├── INTERNAL_SLOT
  │        │
  │        ▼
  │      DIM30
  │        │
  │        ▼
  │     OBJECT_ID
  │
  ├── CONF_IDX
  │        │
  │        ▼
  │     EN_CONF
  │
  └── VALUE
           │
           ▼
   property-specific
     interpretation
```

# Catalogue Configuration Schema

The catalogue database effectively provides a schema for interpreting much of the configuration transported through `DIM35`.

## EN_CONF

`EN_CONF` defines configuration properties associated with Objects.

Conceptually:

```text id="dcr022"
Object
  │
  ├── idx 0 → property
  ├── idx 1 → property
  ├── idx 2 → property
  └── ...
```

The `idx` value corresponds directly to the configuration index carried by `DIM35` in the mappings investigated so far.

## EN_CONF_RANGE

`EN_CONF_RANGE` defines possible values or ranges for configuration properties.

Depending on the property, it can provide information such as:

```text id="dcr023"
0 → Low
1 → Medium
2 → High
3 → Maximum
```

or define a numeric interval.

The raw `DIM35` value therefore does not always need to be displayed directly to the user.

Instead:

```text id="dcr024"
DIM35 raw value
       │
       ▼
EN_CONF / EN_CONF_RANGE
       │
       ▼
MyHOME Suite GUI value
```

## Firmware-Specific Filtering

The generic configuration schema can contain more properties and values than a particular Device firmware actually supports.

MyHOME Suite uses filtering information to restrict this generic schema.

Important tables include:

```text id="dcr025"
EN_FILTER
EN_FILTER_RANGE
```

These allow properties or individual values to be removed for particular Device/firmware contexts.

Conceptually:

```text id="dcr026"
Generic Object configuration
           │
           ▼
       EN_CONF
           │
           ▼
     EN_CONF_RANGE
           │
           ▼
   Firmware filtering
           │
           ▼
Configuration actually
shown by MyHOME Suite
```

See [[Configuration Filters]].

# Examples
## Sensor Configuration

Device `08CF44BF` provides a useful example.

Its first Module was configured with Object ID `128`: "Scenarios daylight and presence sensor"

The Device returned:

```text id="dcr028"
DIM35 idx 10, slot 1 = 0
DIM35 idx 11, slot 1 = 0
DIM35 idx 12, slot 1 = 0
DIM35 idx 20, slot 1 = 1
DIM35 idx 22, slot 1 = 1
```

### Timing Properties

For Object `128`, the catalogue maps:

| Index | Property             |
| ----: | -------------------- |
|  `10` | Time delay — Hours   |
|  `11` | Time delay — Minutes |
|  `12` | Time delay — Seconds |

Therefore:

```text id="dcr029"
idx 10 = 0
idx 11 = 0
idx 12 = 0
```

corresponds to:

```text id="dcr030"
Hours   = 0
Minutes = 0
Seconds = 0
```

matching the MyHOME Suite configuration.

### PIR Sensitivity

For the same Object:

| Index | Property          |
| ----: | ----------------- |
|  `20` | PIR sensitivity   |


with the catalogue enumeration:

| Value | Meaning |
| ----: | ------- |
|   `0` | Low     |
|   `1` | Medium  |
|   `2` | High    |
|   `3` | Maximum |

The captured value:

```text id="dcr032"
idx 20 = 1
```

therefore means:

```text id="dcr033"
PIR sensitivity = Medium
```

### Detection Scheme

Object `128` also defines:

| Index | Property          |
| ----: | ----------------- |
|  `22` | Detection scheme  |

with generic values including:
| Value | Meaning   |
| ----: | --------- |
|   `1` | PIR only  |
|   `2` | US only   |
|   `3` | PIR and US|
|   `4` | PIR or US |

The captured value:

```text id="dcr036"
idx 22 = 1
```

therefore corresponds to:

```text id="dcr037"
Detection scheme = PIR only
```

Firmware-specific filters further restrict which of these generic choices are actually presented by MyHOME Suite.

This example illustrates the complete decoding process:

```text id="dcr038"
DIM30
slot 1 → Object 128
        │
        ▼
DIM35
idx 20 → value 1
        │
        ▼
EN_CONF
idx 20 → PIR sensitivity
        │
        ▼
EN_CONF_RANGE
1 → Medium
        │
        ▼
MyHOME Suite
"PIR sensitivity: Medium"
```

## Scheduled Scenario PLUS

Object `406`, **Scheduled scenario PLUS**, demonstrates that DIM35 can describe a completely different type of Object using the same transport mechanism.

Its relevant configuration includes:

| Index | Meaning            |
| ----: | ------------------ |
|   `0` | Low CEN component  |
|   `1` | High CEN component |
|   `2` | First button       |
|   `3` | Second button      |

For one Module, captured configuration values included:

```text id="dcr039"
idx 0 = 33
idx 1 = 0
idx 2 = 5
idx 3 = 6
```

For another Module:

```text id="dcr040"
idx 0 = 33
idx 1 = 0
idx 2 = 7
idx 3 = 8
```

This demonstrates an important property of `DIM35`:

> `DIM35` itself does not define what the configuration value means. The **Object schema** defines the meaning.

The same `DIM35` mechanism can therefore transport configuration for actuators, commands, sensors, scenarios, and other Object types.

## Shutter Actuator

Object `218`, **Shutter actuator**, exposes a much larger configuration schema.

Its configuration properties include settings such as:

- Operating mode
- Shutter type
- Stop pulse duration
- Tilting
- Rolling
- Local button
- Priority
- Preset number
- Preset positions
- Groups

These are represented by different `EN_CONF.idx` entries.

The same basic decoding rule still applies:

```text id="dcr042"
Module
  ↓
Object 218
  ↓
DIM35 CONF_IDX
  ↓
EN_CONF.idx
  ↓
Shutter property
```

This illustrates why `DIM35` should be understood as a **generic Object-configuration transport**, not as a protocol specifically for command Modules or one particular Device family.

# Caveats
## Configuration Depends on the Object

A critical rule for decoding diagnostic configuration is:

> **Never interpret a DIM35 index without first determining the Object associated with the Module.**

For example:

```text id="dcr043"
DIM35 idx 3
```

is incomplete information.

The meaningful unit is:

```text id="dcr044"
Object ID
+
CONF_IDX
+
VALUE
```

or more explicitly:

```text id="dcr045"
Module
  ↓
Object
  ↓
Configuration index
  ↓
Value
```

This is why `DIM30` enumeration must precede `DIM35` interpretation.

## Configuration Depends on Firmware

Knowing the Object alone may still not be sufficient to reproduce the MyHOME Suite UI exactly.

The Device firmware determines which Objects, properties, and values are actually supported.

The effective configuration model is therefore closer to:

```text id="dcr046"
Device
  │
  ▼
Firmware
  │
  ▼
Module
  │
  ▼
Object
  │
  ▼
Generic configuration schema
  │
  ▼
Firmware restrictions
  │
  ▼
Effective configuration
```

This distinction explains why the catalogue can define a configuration option that is not shown for every Device implementing the same Object.

## DIM35 Is Not the Only Configuration Dimension

Although DIM35 is the best-understood general configuration mechanism, it should not be treated as the only possible configuration response.

### Object-Specific Dimensions

Some Devices return additional dimensions during the configuration phase.

`DIM310`, for example, has been observed in a small number of `WHO1001` interviews.

Its exact semantics have not yet been established.

This suggests the broader model:

```text id="dcr047"
Configuration response
        │
        ├── DIM35
        │     └── generic Object properties
        │
        ├── DIM310
        │     └── Object-specific information
        │
        └── other dimensions
              └── potentially Device/Object-specific
```

The set of dimensions observed in current captures should therefore not be considered an exhaustive list of all possible `WHO1001` configuration dimensions.



# Complete Configuration-Read Model

The current WHO1001 model can be summarized as:

```text id="dcr054"
DEVICE INTERVIEW
      │
      ├── DIM1   identity
      ├── DIM2   firmware
      ├── DIM3–7 device information
      └── DIM13  hardware ID
      │
      ▼
MODULE ENUMERATION
      │
      ├── DIM30
      │      ├── internal slot
      │      └── Object ID
      │
      └── DIM32 where applicable
      │
      ▼
CONFIGURATION REQUEST
      │
      └── DIM38
      │
      ▼
CONFIGURATION RESPONSE
      │
      ├── DIM35
      │      ├── internal slot
      │      ├── configuration index
      │      └── value
      │
      └── Object-specific dimensions
      │
      ▼
CATALOGUE DECODING
      │
      ├── EN_KEY_OBJECT
      ├── EN_CONF
      ├── EN_CONF_RANGE
      ├── EN_FILTER
      └── EN_FILTER_RANGE
      │
      ▼
EFFECTIVE MODULE CONFIGURATION
      │
      ▼
WHAT6 / READ COMPLETION
```
# See Also

* [[OpenWebNet Diagnostic Protocol]]
* [[Diagnostic Device Discovery]]
* [[Diagnostic Device Interview]]
* [[Device Modules and DIM30]]
* [[Objects]]
* [[Virgin Objects]]
* [[Module Addressing and DIM32]]
* [[DIM35 - Module Configuration]]
* [[Configuration Filters]]
* [[Diagnostic Device Programming]]
* [[Diagnostic DIM Reference]]
* [[Diagnostic WHAT Reference]]
* [[MHCatalogue Configuration Schema]]
* [[Open Questions]]
