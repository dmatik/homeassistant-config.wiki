# What
This is alternative option for integration of Switcher devices in Home Assistant.  
There are two existing components, both developed by [TomerFi](https://github.com/TomerFi) for that: 
* "switcher_aio" - Very old custom component and has issues with newer versions of HA.
* "switcher_kis" - Newer component, already part of official HA releases. However it has very limited functionality. Also some people report they are getting timeouts while trying to load it during HA startup.  

In this solution we will be using [**Switcher WebAPI**](https://github.com/TomerFi/switcher_webapi), running in docker, developed also by [TomerFi](https://github.com/TomerFi).

# Prerequisites
* Install and configure your Switcher device.
* Collect the following information from the device’s (Use this [script](https://github.com/TomerFi/aioswitcher/blob/dev/scripts/discover_devices.py) to retrieve the device_id, more on this below):
  * ip_address
  * device_id
* Install docker (preferably with docker-compose)

# How
## Discover Devices Info
1. Install latest Python (Currently 3.9).
2. Install "aioswitcher" module with the below command.
```
pip install aioswitcher
```
3. Download the [script](https://github.com/TomerFi/aioswitcher/blob/dev/scripts/discover_devices.py).
4. Run the following command from the folder you put the script, this will run the discovery for 30 seconds.
```
python discover_devices.py 30
```

Should look like this:
```
C:\Downloads\HA\aioswitcher-dev\scripts>python discover_devices.py 5
{   'auto_shutdown': '03:00:00',
    'device_id': 'XXXXXX',
    'device_state': <DeviceState.OFF: ('0000', 'off')>,
    'device_type': <DeviceType.MINI: ('Switcher Mini', '0f', <DeviceCategory.WATER_HEATER: 1>)>,
    'electric_current': 0.0,
    'ip_address': 'X.X.X.X',
    'last_data_update': datetime.datetime(2021, 7, 10, 19, 59, 22, 291648),
    'mac_address': 'XX:XX:XX:XX:XX:XX',
    'name': 'Switcher Mini 3472',
    'power_consumption': 0,
    'remaining_time': '00:00:00'}
```


## WebAPI container
Setup Switcher WebAPI container in docker using its the [documentation](https://switcher-webapi.tomfi.info).  
This is example of working Docker Compose (change to your values):

```YAML

        switcher_webapi:
            image: tomerfi/switcher_webapi:latest
            container_name: switcher_webapi
            hostname: switcher_webapi
            restart: always
            network_mode: bridge
            ports:
              - 8000:8000
            environment:
                TZ: "Asia/Jerusalem" 
```

_**If you are using ARM system, like PRI, please use the below image:**_
[https://hub.docker.com/r/avishayil/switcher_webapi](https://hub.docker.com/r/avishayil/switcher_webapi)


## RESTful commands
Define RESTful commands in HA, to be used in scripts.  
**_Change to your IP and port below._**

```YAML
rest_command:

  switcher_turn_on:
    url: http://{{switcher_web_api_ip}}:{{switcher_web_api_port}}/switcher/turn_on?id={{switcher_device_id}}&ip={{switcher_ip}}
    method: "POST"

  switcher_turn_on_timer:
    url: http://{{switcher_web_api_ip}}:{{switcher_web_api_port}}/switcher/turn_on?id={{switcher_device_id}}&ip={{switcher_ip}}
    method: "POST"
    payload: '{"minutes": "{{minutes}}"}'

  switcher_turn_off:
    url: http://{{switcher_web_api_ip}}:{{switcher_web_api_port}}/switcher/turn_off?id={{switcher_device_id}}&ip={{switcher_ip}}
    method: "POST"
```

## Sensors
Define RESTful Sensor and other Template sensors depending on it in HA.  
**_Change to your IP and port below._**

```YAML
sensor:
      - platform: rest
        resource: http://<<WEB_API_IP>>:8000/switcher/get_state?id=<<DEVICE_ID>>&ip=<<SWITCHER_IP>>
        name: Switcher WebAPI
        json_attributes:
          - state
          - time_left
          - auto_off
          - power_consumption
          - electric_current
        value_template: 'OK'

      - platform: template
        sensors:
          switcher_webapi_time_left:
            friendly_name: "Time Left"
            icon_template: mdi:timelapse
            value_template: >-
              {% if is_state("sensor.switcher_webapi_state", "off") %}
                  off
              {% else %}
                  {% set hour = states.sensor.switcher_webapi.attributes.time_left.split(':')[0] %}
                  {% set min = states.sensor.switcher_webapi.attributes.time_left.split(':')[1] %}
                  {% set sec = states.sensor.switcher_webapi.attributes.time_left.split(':')[2] %}
                  {{ hour | int }}h {{ min | int }}m
              {% endif %}
    
          switcher_webapi_auto_off_time:
            friendly_name: "Auto Off"
            icon_template: mdi:av-timer
            value_template: >-
              {% if is_state("sensor.switcher_webapi_state", "off") %}
                  off
              {% else %}
                  {% set hour = states.sensor.switcher_webapi.attributes.time_left.split(':')[0] %}
                  {% set min = states.sensor.switcher_webapi.attributes.time_left.split(':')[1] %}
                  {% set sec = states.sensor.switcher_webapi.attributes.time_left.split(':')[2] %}
                  {% set seconds = hour | int *3600 + min | int * 60 + sec | int * 1  %}
                  {{ ( now().timestamp() + seconds ) | timestamp_custom("%H:%M") }}
              {% endif %}

          switcher_webapi_electric_current:
            friendly_name: "Electric Current"
            icon_template: mdi:flash
            unit_of_measurement: A
            value_template: >-
              {{ state_attr('sensor.switcher_webapi', 'electric_current') }}

          switcher_webapi_power_consumption:
            friendly_name: "Power Consumption"
            icon_template: mdi:flash
            unit_of_measurement: kW
            value_template: >-
              {{ state_attr('sensor.switcher_webapi', 'power_consumption') }}

          switcher_webapi_state:
            friendly_name: "State"
            icon_template: mdi:shower
            value_template: >-
               {% if state_attr('sensor.switcher_webapi', 'state') == 'ON' %}
                  on
               {% else %}
                  off
               {% endif %}
```

## Input Select
Define Input Select in HA, to select the timings for the Turn On with timer script.

```YAML
input_select:
      switcher_timer_minutes_input_select:
          name: Timer minutes
          options:
              - 15
              - 30
              - 45
              - 60
```

## Scripts
Define scripts in HA for turning on the Switcher, with and without timers, and turning it off.

```YAML
script:
      switcher_turn_on_timer_script:
          alias: On with Timer
          sequence:
              - service: rest_command.switcher_turn_on_timer
                data_template:
                  switcher_web_api_ip: <<WEB_API_IP>>
                  switcher_web_api_port: 8000
                  switcher_device_id: <<DEVICE_ID>>
                  switcher_ip: <<SWITCHER_IP>>
                  minutes: '{{ states("input_select.switcher_timer_minutes_input_select") }}'
              - service: homeassistant.update_entity
                entity_id: sensor.switcher_webapi

      switcher_turn_on:
          alias: Turn On
          sequence:
              - service: rest_command.switcher_turn_on
                data_template:
                  switcher_web_api_ip: <<WEB_API_IP>>
                  switcher_web_api_port: 8000
                  switcher_device_id: <<DEVICE_ID>>
                  switcher_ip: <<SWITCHER_IP>>
              - service: homeassistant.update_entity
                entity_id: sensor.switcher_webapi

      switcher_turn_off:
          alias: Turn Off
          sequence:
              - service: rest_command.switcher_turn_off
                data_template:
                  switcher_web_api_ip: <<WEB_API_IP>>
                  switcher_web_api_port: 8000
                  switcher_device_id: <<DEVICE_ID>>
                  switcher_ip: <<SWITCHER_IP>>
              - service: homeassistant.update_entity
                entity_id: sensor.switcher_webapi
```

## Switch
Define Switch in HA, which uses the sensor and scripts we defined before.

```YAML
switch:
      - platform: template
        switches:

          switcher_webapi:
              friendly_name: Boiler
              icon_template: mdi:shower
              value_template: "{{ is_state('sensor.switcher_webapi_state', 'on') }}"
              turn_on:
                  service: script.turn_on
                  data:
                    entity_id: script.switcher_turn_on
              turn_off:
                  service: script.turn_on
                  data:
                    entity_id: script.switcher_turn_off
```

# UI
This is it. All that is left to define a nice UI and use all the above entities.
But this is for another guide.