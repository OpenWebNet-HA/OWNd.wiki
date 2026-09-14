# Overview

A **Virgin Object** represents the initial configurable function class associated with a Module before a specific Object is selected.

It acts as an intermediate layer between the Module and the Objects that can potentially be assigned to it:

```text
Module
  │
  ▼
Virgin Object
  │
  ▼
Compatible Objects
  │
  ▼
Selected Object
```

In the MH Catalogue database, Virgin Objects are primarily represented by `EN_VIRGIN_OBJECT`.

# Role in the Catalogue

Virgin Objects help define **which functions a configurable Module can support**.

A Virgin Object does not necessarily describe the Module's current function. Instead, it can identify a family of compatible Objects from which the actual function is selected.

For example, a sensor Module may initially belong to a Virgin Object representing a generic daylight/motion sensor and allow several specific sensor Objects.

## Virgin Object to Object Mapping

The relationship between Virgin Objects and normal Objects is represented by `AS_OBJECT_VIRGIN_OBJECT`.

Conceptually:

```text
Virgin Object
  ├── Object A
  ├── Object B
  └── Object C
```

This is a one-to-many compatibility relationship: one Virgin Object can permit several alternative Objects.

The existence of this relationship alone does not mean that every mapped Object is available on every Device. Firmware and Module restrictions must also be considered.

## Firmware and Module Context

The main structures involved are:

| Table | Role |
|---|---|
| `EN_VIRGIN_OBJECT` | Defines Virgin Objects |
| `AS_OBJECT_VIRGIN_OBJECT` | Maps Virgin Objects to compatible Objects |
| `AS_FIRMWARE_VIRGIN_OBJECT` | Associates Virgin Object definitions with firmware |
| `EN_SLOT_KO_VIRGIN` | Associates Virgin Objects with internal Module slots |
| `AS_OBJECT_FIRMWARE` | Defines Objects supported by firmware |
| `EN_SLOTS` | Defines Module/Object availability and slot structure |

The effective Object choices therefore depend on several constraints rather than on the Virgin Object alone.

# Determining Allowed Objects

The current model for determining the Objects available to a Module is:

```text
Device
  │
  ▼
Firmware
  │
  ▼
Module
  │
  ▼
Virgin Object
  │
  ▼
Virgin-compatible Objects
  │
  ∩
Firmware/Module-supported Objects
  │
  ▼
Allowed Objects
```

In practical terms:

1. Identify the Device and firmware.
2. Identify the Virgin Object associated with the Module/internal slot.
3. Find its candidate Objects through `AS_OBJECT_VIRGIN_OBJECT`.
4. Determine which Objects the firmware exposes for that Module through `AS_OBJECT_FIRMWARE` and `EN_SLOTS`.
5. Intersect the two sets.

This produces the effective set of Objects that can be selected for the Module.

# Example: `08CF44BF`

Device `08CF44BF` provides a useful example.

Its physical Device description is **IP55 PIR wall mounted sensor, long range**.

## Module 1

For the investigated catalogue firmware, internal slot 1 is associated with Virgin Object `515`, described as **Daylight and motion sensor virgin**.

`AS_OBJECT_VIRGIN_OBJECT` associates it with six Objects:

| Object ID | Object |
|---:|---|
| `119` | Stand alone presence sensor |
| `128` | Scenarios daylight and presence sensor |
| `164` | Scenarios daylight sensor |
| `165` | Scenarios presence sensor |
| `166` | Stand alone daylight sensor |
| `168` | Stand alone daylight and presence sensor |

The firmware exposes the same six Objects for that Module.

This matches the set of **Function type** alternatives available in MyHOME Suite.

The correspondence strongly supports the interpretation of Virgin Objects as part of the catalogue's configurable-Object selection mechanism.

## Modules 2–17

Modules 2–17 behave differently.

When enabled, these Modules expose only Object `431`, **IR scenario control**.

This demonstrates that a Device can contain both:

- Modules with several selectable Objects;
- Modules whose Object choice is effectively fixed.

# Relationship with `DIM30`

`DIM30` reports the Object associated with each internal Module slot.

For a configured Module, this can be a normal Object:

```text
*#1001*0015*30*1*164*0##
```

Here internal slot `1` reports Object `164`, **Scenarios daylight sensor**.

Other `DIM30` entries can expose values associated with unconfigured or alternative Module states.

However, the final `DIM30` flag must **not** be interpreted as selecting between the normal Object and Virgin Object namespaces. Capture evidence has disproved that simple interpretation.

See [[Device Modules and DIM30]].

# Virgin Objects vs Objects

Virgin Objects and Objects serve different purposes:

| Virgin Object | Object |
|---|---|
| Represents a configurable function class | Represents a specific logical function |
| Primarily defined by `EN_VIRGIN_OBJECT` | Primarily defined by `EN_KEY_OBJECT` |
| Can map to multiple compatible Objects | Defines a concrete Module function |
| Participates in Object selection | Determines the configuration schema |
| Used with firmware/Module constraints | Reported as the selected function through `DIM30` |

The distinction can be summarized as:

```text
Virgin Object
     │
     │ selection
     ▼
   Object
     │
     │ configuration
     ▼
 EN_CONF
```

# Relationship with Configuration

Configuration properties belong to the selected **Object**, not directly to the Virgin Object.

Once an Object has been selected, its configuration schema is resolved through `EN_CONF` and `EN_CONF_RANGE`, with firmware-specific restrictions applied where necessary.

Therefore the complete model is:

```text
Module
  │
  ▼
Virgin Object
  │
  ▼
Allowed Object
  │
  ▼
EN_CONF
  │
  ▼
Configuration
```

This separates two distinct operations:

1. **Function selection** — which Object the Module implements.
2. **Function configuration** — how that selected Object behaves.

# See Also

- [[Objects]]
- [[Device Modules and DIM30]]
- [[MHCatalogue Object Model]]
- [[MHCatalogue Configuration Schema]]
- [[MH Catalogue Database]]
- [[Diagnostic Device Interview]]
- [[Diagnostic Configuration Reading]]