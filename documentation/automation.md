## Automation

### entity states

```
  {# check if state matches string, or one of the given strings in list #}
  {{ is_state(scheduler, ['on', 'active']) }}
  {# expand the given list - select entities where state eq on - convert to list - count - and check if >0 #}
  {{ window_sensor is not none and
    expand(window_sensor) | selectattr('state', 'eq', 'on') | list | count > 0 }}
```

### number of traces

```yaml
trace:
  stored_traces: 20
```

### filter list

That actual example **doesn't work**
error *UndefinedError: 'homeassistant.helpers.template.states.TemplateState object' has no attribute 'min_temp'*
and *UndefinedError: 'homeassistant.helpers.template.states.TemplateState object' has no attribute 'max_temp'*

Filtering a list of thermostat entities, to support desired target temperature.
With `expand(thermostat_entities)` the list will be expanded groups and areas to full state objects.
The `selectattr` functions filter the list based on checked attribute values.
While `selectattr('temperature', 'ne', target_temp)` checks if current target temperature is not equal to target_temp
`selectattr('min_temp', 'le', target_temp)` checks min_temp is lower or equal to target_temp
and `selectattr('max_temp', 'ge', target_temp)` checks max_temp is greater or equal to target_temp.
At last `map(attribute='entity_id') | list` maps the wanted attribute entity_id
and converts the resulting bunge of objects to list of entity_id.

```yaml
- variables:
    target_entities: > # select only thermostats supporting desired target temperature
      {{ expand(thermostat_entities)
          | selectattr('temperature', 'ne', target_temp)
          | selectattr('min_temp', 'le', target_temp)
          | selectattr('max_temp', 'ge', target_temp)
          | map(attribute='entity_id') | list
          }}
```

## triggers

`trigger` entity for automation after triggering event

```yaml
trigger:
  id: homeassistant_start
  idx: '9'
  alias: Home Assistant startet
  platform: homeassistant
  event: start
  description: Home Assistant starting
```

```yaml
trigger:
  id: homeassistant_shutdown
  idx: '10'
  alias: Home Assistant stopping
  platform: homeassistant
  event: shutdown
  description: Home Assistant stopping
```

```yaml
trigger:
  id: external_temperature_sensor
  idx: '0'
  alias: Temperature on remote sensor changed
  platform: temperature.changed
  description: state of sensor.wozi_temperature
  entity_id: sensor.wozi_temperature
  from_state:
    entity_id: sensor.wozi_temperature
    state: '19.15'
    attributes:
      state_class: measurement
      entity_id:
        - sensor.eingangstur_temperature
        - sensor.wohnzimmer_klima_anzeige_temperature
      unit_of_measurement: °C
      device_class: temperature
      icon: mdi:calculator
      friendly_name: Wohnzimmer Temperatur Median
    last_changed: '2026-11-06T09:03:19.743010+00:00'
    last_reported: '2026-11-06T09:03:19.743010+00:00'
    last_updated: '2026-11-06T09:03:19.743010+00:00'
    context:
      id: 01M6R1J8NZ965WN72CARZJQS72
      parent_id: null
      user_id: null
  to_state:
    entity_id: sensor.wozi_temperature
    state: '19.35'
    attributes:
      state_class: measurement
      entity_id:
        - sensor.eingangstur_temperature
        - sensor.wohnzimmer_klima_anzeige_temperature
      unit_of_measurement: °C
      device_class: temperature
      icon: mdi:calculator
      friendly_name: Wohnzimmer Temperatur Median
    last_changed: '2026-11-06T09:04:31.160368+00:00'
    last_reported: '2026-11-06T09:04:31.160368+00:00'
    last_updated: '2026-11-06T09:04:31.160368+00:00'
    context:
      id: 01M6R1MEDRZKD6X3DRRSHMEQG4
      parent_id: null
      user_id: null
  for: null
```

## actions

## Jinja2 templates

`{{ time_since(states.sensor.wohnzimmer_klima_anzeige_temperature.last_changed) }}`

### write ZigBee cluster attribute

[ZigBee write attribute](https://www.home-assistant.io/actions/zha.set_zigbee_cluster_attribute/)

```yaml
```

### how-to

#### throttle triggering

1. create a variable
2. test for time since last trigger
3. use time since last trigger in condition

```yaml
variables:
  seconds_since_last_triggered: > # calculate last_triggered offset
    {% set ts_last_triggered = as_timestamp(this.attributes.last_triggered | default(0)) %}
    {{ as_timestamp(now()) - ts_last_triggered }}
```

```yaml
conditions:
  - condition: template
    value_template: > # only run, if more time since last triggering
      {{ seconds_since_last_triggered >= 300 }}
```

combined

```yaml
conditions:
  - condition: template
    value_template: >
      {% set ts_last_triggered = as_timestamp(this.attributes.last_triggered | default(0)) %}
      {% set seconds_since_ts = as_timestamp(now()) - ts_last_triggered %}
      {{ seconds_since_ts >= 60 }}
    enabled: false
```

#### trigger entity_id

When triggered, trigger.entity_id shows which entity triggered.
Even configured trigger on device_id shows entity_id.

```yaml
trigger.entity_id: sensor.wohnzimmer_klimasensor_temperature
trigger.entity_id: sensor.aussentemperatur_dew_point
trigger.entity_id: sensor.wohnzimmer_klima_anzeige_temperature
```

Using variables, the triggering entity and correspondong device can be determined.

```yaml
variables:
  source_entity: '{{ trigger.entity_id }}'
  source_device: '{{ device_id(source_entity) }}'
```

#### trigger state

```yaml
trigger: state
entity_id: binary_sensor.front_door
not_to:
  - "unknown"
  - "unavailable"
```

#### checking and counting input states

```yaml
variables:
  is_winter: > # winter_mode unset or any is on
    {{ winter_mode is none or expand(winter_mode) | selectattr('state', 'in', ['on', 'active']) | list | count > 0 }}
```

#### ZigBee via ZHA

```yaml
action: zha.set_zigbee_cluster_attribute
data:
  ieee: "{{ device_attr('light.room3', 'identifiers') | selectattr(0,'eq','zha') | map(attribute=1) | first }}"
  endpoint_id: 1
  cluster_id: 0xFC11
  attribute: 0x600D
  value: "{{ temperature_source_value * 100 | round(1) }}"
enabled: false
```

Jinja function call `device_attr("sensor.aussentemperatur_dew_point","identifiers")` returns `{('zha', 'bc:93:2a:ff:fe:7b:e1:d9')}`

`ieee: "{{ device_attr('device_id or entity_id', 'identifiers') | selectattr(0,'eq','zha') | map(attribute=1) | first }}"`
checks for a map where **first attribute eq zha** and filters second attribute returning the first occurance
which is most definitely the only occurance

#### ZigBee via MQTT, ZigBee2MQTT

Jinja function call `device_attr("climate.wohnzimmer_hkr","identifiers")` returns `{('mqtt', 'zigbee2mqtt_0xf044d3fffe5d8704')}`

```yaml
action: zha.set_zigbee_cluster_attribute
data:
  ieee: "{{ device_attr('climate.wohnzimmer_hkr', 'identifiers') | selectattr(0,'eq','zha') | map(attribute=1) | first }}"
  endpoint_id: 1
  cluster_id: 0xFC11
  attribute: 0x600D
  value: "{{ temperature_source_value * 100 | round(1) }}"
enabled: false
```

#### Automation disabled after Home Asstistant startup

```yaml
automation:
  - alias: "Automation disabled after Home Asstistant startup"
    initial_state: false # disabled after Home Asstistant startup
```

## blueprint

### input selector

You can make a selector optional with declaring an empty default.
However, this default needs to reflect the selectors return.
For selector with attribute **multiple==true an empty list** `default: []` needs to be declared
otherwise an empty entity `default:` is correct.
If you define an selector with multiple==true and empty default the selector will not show up in the configuration.

```yaml
  input:
    trv: # choose TRV
      name: Radiator TRV
      description: **NO default**, value is mandatory, selector will show
      selector:
        device:
          multiple: true
          entity:
            - domain: climate
    window_sensor: # contact sensor on windows or doors
      name: (Optional) Window sensor
      description: **empty default**, value is optional, **selector will NOT show**
      selector:
        entity:
          multiple: true
          filter:
            - domain:
              - binary_sensor
      default: # if multiple==true an empty list would be necessary
    persons:
      name: (optional) Persons for presence detection
      description: **empty list default**, value is optional, selector will show
      selector:
        entity:
          multiple: true
          filter:
            - domain:
              - person
              - device_tracker
              - input_boolean
      default: [] # if multiple==true an empty list is necessary
```

Make sure you check for **none** value in the script.

`{{ is_device_attr("a1b2c3d4e5f6a1b2c3d4e5f6", "manufacturer", "Philips") }}`


### filtering

```jinja2
{% set ns = namespace(attr_dict=[]) %}
{%- set f = ((states.sensor.current_ote_energy_cost.attributes)|list)[0:24] %}
{%- for e in f%}
  {%- set ns.attr_dict = ns.attr_dict + [(e, state_attr('sensor.current_ote_energy_cost', e))] %}
{%- endfor %}
{%- set price_map = dict(ns.attr_dict) %}
{%- set price_sort = price_map.values()|list %}
{%- set keys_list = price_map.keys()|list %}
{%- set ns = namespace(combo=[]) %}
{%- for p in keys_list %}
  {%- set p = p|int %}
  {%- if p < 24 %}
    {%- set ns.combo = ns.combo + [(p, ((price_sort)[p-1] + (price_sort)[p])|round(2))] %}
  {%- else %}
    {%- set ns.combo = ns.combo + [(24, ((price_sort)[23] + (price_sort)[0])|round(2))] %}
  {%- endif %}{%- endfor %}
{%- set mapper = dict(ns.combo) %}
{%- set key = mapper.keys()|list %}
{%- set val = mapper.values()|list %}
{%- set val_min = mapper.values()|min %}
{{ key[val.index(val_min)] }}
```

### action selector

```
    action_start:
      name: (Optional) Actions On Start
      description: Additional action(s) to run, on starting.
      selector:
        action: {}
      default: []
    action_finish:
      name: (Optional) Actions When Finished
      description: Additional action(s) to run, when finished.
      selector:
        action: {}
      default: []
```

```
    - conditions: # dummy
        - "{{ action_start is not none }}"
      sequence:
        - alias: "Run the configured start action"
          choose: []
          default: !input action_start
```

```
  - choose:
    - conditions: # dummy
        - "{{ action_finish is not none }}"
      sequence:
        - alias: "Run the configured finished action"
          choose: []
          default: !input action_finish
```

### convert IEEE EUI64

```yaml
"ieee_list": [66, 130, 129, 254, 255, 182, 198, 124],
"ieee_string": ":::::::"
```

```
eui64_address: > # convert EUI64
  {# ieee=[66, 130, 129, 254, 255, 182, 198, 124] #}
  {% if 8 == ieee | count %}
    {# list of 8 byte elements #}
    {{ "%02X:%02X:%02X:%02X:%02X:%02X:%02X:%02X"
        | format(ieee[7],ieee[6],ieee[5],ieee[4],ieee[3],ieee[2],ieee[1],ieee[0]) }}
  {% else %}
    {# string of 8 hex byte elements separated with : #}
    {{ ieee }}
  {% endif %}
```

```
eui64_address: > # convert EUI64
  {# ieee=[66, 130, 129, 254, 255, 182, 198, 124] #}
  {% if 8 == ieee | count %}
    {# list of 8 byte elements #}
    {% set ns = namespace(temp=[]) %}
    {% for DEC in ieee | reverse %}
      {% set ns.temp = ns.temp + ["%02X" | format(DEC)] %}
    {% endfor %}
    {{ ns.temp | list | join(':') }}
  {% else %}
    {# string of 8 hex byte elements separated with : #}
    {{ ieee }}
  {% endif %}
```

### script
