# SmartMeterOSGP Binding

_Give some details about what this binding is meant for - a protocol, system, specific device._

_If possible, provide some resources like pictures (only PNG is supported currently), a video, etc. to give an impression of what can be done with this binding._
_You can place such resources into a `doc` folder next to this README.md._

_Put each sentence in a separate line to improve readability of diffs._

## Supported Things

_Please describe the different supported things / devices including their ThingTypeUID within this section._
_Which different types are supported, which models were tested etc.?_
_Note that it is planned to generate some part of this based on the XML files within ```src/main/resources/OH-INF/thing``` of your binding._

- `bridge`: Short description of the Bridge, if any
- `optical`: Short description of the Thing with the ThingTypeUID `optical`

## Discovery

_Describe the available auto-discovery features here._
_Mention for what it works and what needs to be kept in mind when using it._

## Binding Configuration

_If your binding requires or supports general configuration settings, please create a folder ```cfg``` and place the configuration file ```<bindingId>.cfg``` inside it._
_In this section, you should link to this file and provide some information about the options._
_The file could e.g. look like:_

```text
# Configuration for the SmartMeterOSGP Binding
#
# Default secret key for the pairing of the SmartMeterOSGP Thing.
# It has to be between 10-40 (alphanumeric) characters.
# This may be changed by the user for security reasons.
secret=openHABSecret
```

_Note that it is planned to generate some part of this based on the information that is available within ```src/main/resources/OH-INF/binding``` of your binding._

_If your binding does not offer any generic configurations, you can remove this section completely._

## Thing Configuration

_Describe what is needed to manually configure a thing, either through the UI or via a thing-file._
_This should be mainly about its mandatory and optional configuration parameters._

_Note that it is planned to generate some part of this based on the XML files within ```src/main/resources/OH-INF/thing``` of your binding._

### `optical` Thing Configuration

| Name               | Type    | Description                           | Default | Required | Advanced |
|--------------------|---------|---------------------------------------|---------|----------|----------|
| port               | text    | Serial port to interface the device   | N/A     | yes      | no       |
| userId             | integer | userId to access the device           | N/A     | no       | no       |
| username           | text    | Username to access the device         | N/A     | no       | no       |
| password           | text    | Password to access the device         | N/A     | yes      | no       |
| refreshInterval    | integer | Interval the device is polled in sec. | 2       | no       | no       |
| logoffInterval     | integer | Interval that the connection is logoff| 900     | no       | no       |
| logoffDuration     | integer | Duration after the logoff before a logon is attempted | 0     | no       | no       |
| idleStartTime      | text    | Logon will not be attempted after this time and until the idle seconds has elapsed | 02:10:00  | no       | no       |
| idleSeconds        | integer | Seconds that the binding will idle every day after the idle start time | 480     | no       | no       |

## Channels

_Here you should provide information about available channel types, what their meaning is and how they can be used._

_Note that it is planned to generate some part of this based on the XML files within ```src/main/resources/OH-INF/thing``` of your binding._

| Channel | Type   | Read/Write | Description                 |
|---------|--------|------------|-----------------------------|
| control | Switch | RW         | This is the control channel |

## Full Example

_Provide a full usage example based on textual configuration files._
_*.things, *.items examples are mandatory as textual configuration is well used by many users._
_*.sitemap examples are optional._

### Thing Configuration

```java
Thing smartmeterosgp:optical:nrgi_meter [ port="/dev/ttyUSB1", password="1234567890abcdef0123", refreshInterval="5", logoffInterval="30" ]
```

### Item Configuration

```java
Number:Energy smartmeter_total_energy_usage  "Total enery usage [%s kWh]" ["Measurement", "Energy"] {channel="smartmeterosgp:optical:nrgi_meter:Fwd_active_energy"}
Number:Power  smartmeter_current_power_usage "Current power usage" ["Measurement", "Power"] {channel="smartmeterosgp:optical:nrgi_meter:Fwd_active_power"}
Number:ElectricCurrent   smartmeter_L1_current "L1 Current" {channel="smartmeterosgp:optical:nrgi_meter:L1_current"}
Number:ElectricCurrent   smartmeter_L2_current "L2 Current" {channel="smartmeterosgp:optical:nrgi_meter:L2_current"}
Number:ElectricCurrent   smartmeter_L3_current "L3 Current" {channel="smartmeterosgp:optical:nrgi_meter:L3_current"}
Number:ElectricPotential smartmeter_L1_voltage "L1 Voltage" {channel="smartmeterosgp:optical:nrgi_meter:L1_voltage"}
Number:ElectricPotential smartmeter_L2_voltage "L2 Voltage" {channel="smartmeterosgp:optical:nrgi_meter:L2_voltage"}
Number:ElectricPotential smartmeter_L3_voltage "L3 Voltage" {channel="smartmeterosgp:optical:nrgi_meter:L3_voltage"}
```

### Sitemap Configuration

```perl
Optional Sitemap configuration goes here.
Remove this section, if not needed.
```

## Any custom content here!

_Feel free to add additional sections for whatever you think should also be mentioned about your binding!_
