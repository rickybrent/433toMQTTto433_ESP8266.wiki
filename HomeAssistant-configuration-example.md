    light:
      - platform: mqtt
        name: "Bedroom Fan"
        command_topic: "home/commands/MQTTtoFan/light"
        state_topic: "home/FanToMQTT"
        state_value_template: "{{ value_json.light }}"
        brightness_command_topic: "home/commands/MQTTtoFan/brightness"
        brightness_scale: 4
        brightness_state_topic: "home/FanToMQTT"
        brightness_value_template: "{{ value_json.brightness }}"
        payload_on: "ON"
        payload_off: "OFF"

    fan:
      - platform: mqtt
        name: "Bedroom Fan"
        command_topic: "home/commands/MQTTtoFan/fan"
        state_topic: "home/FanToMQTT"
        state_value_template: "{{ value_json.fan }}"
        payload_on: "ON"
        payload_off: "OFF"
        speed_command_topic: "home/commands/MQTTtoFan/speed"
        speed_state_topic: "home/FanToMQTT"
        speed_value_template: "{{ value_json.speed }}"
        payload_high_speed: "3"
        payload_medium_speed: "2"
        payload_low_speed: "1"

    # input_slider and automation sections needed for better fan control.
    input_slider:
      bedroom_fan_speed:
        name: "Fan Speed"
        icon: mdi:fan
        initial: 0
        min: 0
        max: 3
        step: 1
    
    automation: 
      - alias: "Bedroom Fan Speed"
        hide_entity: True
        trigger:
          platform: state
          entity_id: input_slider.bedroom_fan_speed
        action:
          service: mqtt.publish
          data:
            topic: "home/commands/MQTTtoFan/speed"
            payload_template: "{{ states('input_slider.bedroom_fan_speed') | int }}"
            retain: false
            qos: 0