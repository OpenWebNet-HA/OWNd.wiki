# Overview

The **MHCatalogue Configuration Schema** defines how MyHOME Suite represents the configurable properties of an Object.

It provides the information required to interpret raw diagnostic values such as those carried by `DIM35`, and also appears to provide the schema used when constructing configuration writes.

At a high level:

```text id="mhc001"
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
Configuration properties
  │
  ▼
Allowed values / ranges
  │
  ▼
Firmware-specific filtering
  │
  ▼
Effective MyHOME Suite configuration
```

The most important tables involved are:

```text id="mhc002"
EN_KEY_OBJECT
EN_CONF
EN_CONF_RANGE
EN_FILTER
EN_FILTER_RANGE
AS_OBJECT_FIRMWARE
```

Additional tables can participate in more specialized configuration logic.

## Core Model

The configuration schema is centered on the Object.

An Object defines a configurable function such as:

- Light actuator
- Dimmer actuator
- Shutter actuator
- Light control
- Scheduled scenario PLUS
- Scenarios daylight and presence sensor
- IR scenario control

Each Object can expose one or more configuration properties.

Conceptually:

```text id="mhc004"
Object
  │
  ├── Configuration property
  │      └── Allowed values
  │
  ├── Configuration property
  │      └── Allowed values
  │
  └── Configuration property
         └── Allowed values
```

The central relationship is:

```text id="mhc005"
EN_KEY_OBJECT
      │
      ▼
EN_CONF
      │
      ▼
EN_CONF_RANGE
```

Firmware-specific tables then restrict that generic model.

# Key tables
## `EN_KEY_OBJECT`

`EN_KEY_OBJECT` represents Objects.

Each Object corresponds to a function that can be associated with a Module.

Examples include:

| Object ID | Description |
|---:|---|
| `6` | Light actuator |
| `8` | Dimmer actuator |
| `128` | Scenarios daylight and presence sensor |
| `164` | Scenarios daylight sensor |
| `218` | Shutter actuator |
| `400` | Light control |
| `406` | Scheduled scenario PLUS |
| `431` | IR scenario control |

In diagnostic communication, the Object ID is typically obtained from `DIM30`.

This creates the first important link:

```text id="mhc006"
DIM30
  │
  └── OBJECT_ID
          │
          ▼
   EN_KEY_OBJECT
```

Once the Object is known, its configuration schema can be resolved.

## `EN_CONF`

`EN_CONF` defines configuration properties associated with an Object.

The most important fields for diagnostic decoding are conceptually:

```text id="mhc007"
id_key_object
idx
configuration metadata
```

The key relationship is:

```text id="mhc008"
EN_CONF.id_key_object
        │
        ▼
EN_KEY_OBJECT
```

while `EN_CONF.idx` corresponds to the configuration index used by `DIM35`.

### Relationship with `DIM35`

A `DIM35` frame has the observed form:

```text id="mhc010"
*#1001*WHERE*35#CONF_IDX#INTERNAL_SLOT*VALUE##
```

The configuration index is resolved as:

```text id="mhc011"
DIM35 CONF_IDX
      │
      ▼
EN_CONF.idx
```

but only after the Object associated with the Module has been identified.

The complete lookup is therefore:

```text id="mhc012"
INTERNAL_SLOT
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
EN_CONF
WHERE id_key_object = OBJECT_ID
  AND idx = CONF_IDX
```

This is one of the most important relationships in the configuration model.

### Configuration Index Is Object-Local

An `EN_CONF.idx` value does not have a universal meaning.

For example `idx = 3` can represent different properties for different Objects.

The meaningful key is therefore effectively `OBJECT_ID + idx`, not `idx` alone.

This mirrors the diagnostic representation:

```text id="mhc015"
Object
  +
CONF_IDX
  +
VALUE
```

## `EN_CONF_RANGE`

`EN_CONF_RANGE` defines the values accepted by a configuration property.

Depending on the property, these can represent:

- enumerations;
- numeric ranges;
- Boolean choices;
- discrete configuration modes;
- address components;
- timing values;
- percentages;
- identifiers.

Conceptually:

```text id="mhc016"
EN_CONF
   │
   ▼
EN_CONF_RANGE
   │
   ├── value 0
   ├── value 1
   ├── value 2
   └── ...
```

### Enumerated Values

For example, an Object may define `PIR sensitivity` with values:
* `0` → Low
* `1` → Medium
* `2` → High
* `3` → Maximum

A diagnostic value `DIM35 VALUE = 1` can therefore be translated into `PIR sensitivity = Medium`.

### Numeric Ranges

Other properties are continuous or integer-based.

Examples include:
- Hours
- Minutes
- Seconds
- Scenario number
- Preset position
- Remote control ID components

For these, `EN_CONF_RANGE` can define limits rather than human-readable enumerations.

# Generic Schema versus Effective Schema

The configuration schema stored in `EN_CONF` and `EN_CONF_RANGE` is often broader than the configuration actually exposed by a particular Device.

The catalogue must therefore distinguish between **Generic Object capability** and **Capability implemented by this firmware**.

The effective configuration is derived from both.

```text id="mhc024"
Generic Object schema
       │
       ▼
Device firmware
       │
       ▼
Firmware support
       │
       ▼
Filtering
       │
       ▼
Effective schema
```

## `AS_OBJECT_FIRMWARE`

`AS_OBJECT_FIRMWARE` associates Objects with firmware implementations.

This is important because an Object may exist generically in the catalogue while not being supported by every firmware version.
This relationship is used when determining which Objects are actually available for a Device.
It is particularly important in conjunction with Module definitions.

For example:

```text id="mhc026"
Device
  │
  ▼
Firmware
  │
  ▼
Module
  │
  ▼
Objects valid for that Module
```

See [[Virgin Objects]] and [[Device Modules and DIM30]].

## Configuration Filtering

Firmware-specific filtering is represented primarily through:

```text id="mhc027"
EN_FILTER
EN_FILTER_RANGE
```

### Implicated tables
These tables refine the generic configuration schema.

#### `EN_FILTER`

`EN_FILTER` can suppress an entire configuration property.
The observed behavior strongly supports the interpretation:

```text id="mhc028"
whole_range = 1
      │
      ▼
Hide / suppress entire property
```

Conceptually:

```text id="mhc029"
Generic Object
   │
   ├── property A
   ├── property B
   └── property C
          │
          ▼
       EN_FILTER
          │
          ▼
      property C hidden
```

The resulting UI exposes only `property A` and `property B`

#### `EN_FILTER_RANGE`

When a property remains available but certain values must be removed, `EN_FILTER_RANGE` is used.

The observed model is:

```text id="mhc031"
whole_range = 0
      │
      ▼
Property remains visible
      │
      ▼
EN_FILTER_RANGE
      │
      ▼
Specific values removed
```

This behavior matches multiple MyHOME Suite UI observations.

### Filtering Examples

#### Shutter Actuator — Object `218`

Object `218` provides several useful examples.

##### Shutter Type

The generic configuration contains multiple possible values.
Firmware filters remove unsupported options so that MyHOME Suite exposes only the allowed values.
Observed UI choices include:

```text id="mhc033"
Standard
Pulse
```

while a generic value is filtered out.
This demonstrates value-level filtering.

##### Preset Number

The generic schema includes:

```text id="mhc034"
Preset 1
...
Preset 10
```

but MyHOME Suite allows selection only from `1 .. 9`
The value corresponding to `10` is filtered.

##### Preset Position `P10`

The configuration schema contains properties for:

```text id="mhc036"
P1
P2
...
P10
```

but `P10` is not user-editable in MyHOME Suite and is fixed at `100%`.

The filtering data suppresses the configuration property associated with `P10`.
This is a strong example of an entire configuration property being present generically but hidden for the effective firmware/UI.

### Sensor Example — Object `128`

Object `128`, **Scenarios daylight and presence sensor**, demonstrates both property-level and value-level filtering.

Its configuration includes:

* `idx 10` → Hours
* `idx 11` → Minutes
* `idx 12` → Seconds
* `idx 20` → PIR sensitivity
* `idx 21` → US sensitivity
* `idx 22` → Detection scheme

#### PIR Sensitivity

The generic enumeration is:
* `0` → Low
* `1` → Medium
* `2` → High
* `3` → Maximum

These values are exposed normally.

#### US Sensitivity

The property represented by `idx 21` exists in the generic Object schema.

For the firmware investigated, it is filtered out.
MyHOME Suite therefore does not expose it.

#### Detection Scheme

The generic Object schema includes values such as:
* `1` → PIR only
* `2` → US only
* `3` → PIR and US
* `4` → PIR or US

The investigated Device exposes only `PIR only` because the unsupported detection modes are filtered.

This provides a clear example of:

```text id="mhc042"
EN_CONF
      │
      ▼
generic property
      │
      ▼
EN_CONF_RANGE
      │
      ▼
generic values
      │
      ▼
EN_FILTER / EN_FILTER_RANGE
      │
      ▼
effective firmware-specific UI
```

### IR Scenario Control — Object `431`

Object `431` provides another useful example.

Its configuration includes properties such as:
* Scenario number
* Regulation type
* Remote control ID
* Push button number

One configuration property contains regulation-type choices.
The generic schema includes more choices than the firmware used by the investigated Device allows.
Firmware filtering removes the unsupported option.
This again demonstrates that:

> The Object schema defines the complete conceptual configuration space, while filters define the subset exposed by a particular firmware.

# Compound Values

Not every user-facing configuration value maps directly to one `DIM35` property.
Some values are split across multiple configuration entries.

## CEN Address

Object `406`, **Scheduled scenario PLUS**, stores a CEN number using two configuration properties.
The observed relationship is:
* `idx 0` → low component
* `idx 1` → high component

The effective value is:
```text id="mhc045"
CEN = LOW + (HIGH << 8)
```

The catalogue schema therefore describes the serialized representation, which may require additional reconstruction before producing the user-facing value.

## Remote Control ID

Object `431` provides another example.

Its Remote control ID is split across `idx 20` (8 bits), `idx 21` (8 bits) and `idx 22` (4 bits) for a total of 20 bits matching the UI range `0 .. 1048575`.

The exact byte/nibble ordering has not yet been fully established.
This demonstrates that the database schema can describe low-level serialized properties rather than only high-level UI values.

# Module Configuration Context

The configuration schema cannot be decoded from `EN_CONF` alone.

The complete context includes:

```text id="mhc052"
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
Configuration property
```

Each level contributes information.
| Context level | Role in configuration decoding |
|---|---|
| **Device** | Determines the physical hardware. |
| **Firmware** | Determines which Modules, Objects, properties, and values are actually implemented. |
| **Module** | Determines where the Object is instantiated within the Device. |
| **Object** | Determines the applicable configuration schema. |
| **Configuration Property** | Determines the meaning of a `DIM35` index and its value. |

The effective decoding key is therefore much richer than simply `idx → property`.

A more accurate model is `Device` + `Firmware` + `Module` + `Object` + `idx` → `effective configuration property`

## Relationship with `DIM30`

`DIM30` identifies the Object associated with a Module.
```text id="mhc055"
*#1001*WHERE*30*INTERNAL_SLOT*OBJECT_ID*FLAG##
```
This creates the mapping of an `OBJECT_ID` to an `INTERNAL_SLOT`, which is required before a later `DIM35` frame can be decoded.

## Relationship with `DIM35`

`DIM35` can be considered a serialized representation of `EN_CONF`.

```text id="mhc061"
EN_CONF
   │
   ├── idx
   ├── type
   ├── range
   └── metadata
        │
        ▼
DIM35
   │
   ├── CONF_IDX
   └── VALUE
```

The database provides the schema, while the Device provides the current values.
```text id="mhc062"
Catalogue
"What does idx 20 mean?"
        │
        ▼
Diagnostic Device
"What is idx 20 currently set to?"
```

# Virgin Objects and Object Selection

The configuration schema also participates in selecting which Object can be assigned to a Module.

The main related tables are:

```text id="mhc065"
EN_VIRGIN_OBJECT
AS_OBJECT_VIRGIN_OBJECT
AS_FIRMWARE_VIRGIN_OBJECT
EN_SLOT_KO_VIRGIN
AS_OBJECT_FIRMWARE
EN_SLOTS
```

The conceptual process is:

```text id="mhc066"
Module
  │
  ▼
Virgin Object
  │
  ▼
Possible Objects
  │
  ▼
Firmware-supported Objects
  │
  ▼
Effective selectable Objects
```

Once an Object has been selected, its `EN_CONF` schema becomes the basis for configuring that Module.

See [[Virgin Objects]].

# Schema versus User Interface

The catalogue should not be interpreted as a literal copy of the MyHOME Suite user interface.

It is more accurate to view it as a lower-level configuration model from which the UI is generated.

The database can contain:

- hidden properties;
- unsupported generic values;
- fixed values;
- serialized sub-fields;
- firmware-specific alternatives;
- internal implementation details.

The UI is therefore the result of multiple processing layers:

```text id="mhc080"
Generic Object model
       │
       ▼
Firmware compatibility
       │
       ▼
Filtering
       │
       ▼
Value composition
       │
       ▼
UI presentation
```

This explains why simply listing every `EN_CONF` row for an Object does not reproduce the MyHOME Suite configuration screen exactly.

# See Also

- [[OpenWebNet Diagnostic Protocol]]
- [[MHCatalogue Database]]
- [[MHCatalogue Object Model]]
- [[Objects]]
- [[Virgin Objects]]
- [[Device Modules and DIM30]]
- [[Diagnostic Configuration Reading]]
- [[DIM35 - Module Configuration]]
- [[Configuration Filters]]
- [[Diagnostic Device Programming]]
- [[Diagnostic DIM Reference]]
- [[Open Questions]]