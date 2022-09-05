The displayed icon can be customized in different ways:

| Name              | Type          | Default                             | Description                                      |
| ----------------- | ------------- | ----------------------------------- | ------------------------------------------------ |
| show_icon         | bool          | `false`                             | Show the icon instead of the text based state    |
| icon              | string        | `icon`                              | Override entity icon or image                    |
|                   | object        |                                     | Override the on or off state icon with state_on / state_off or _[Conditions](#icon-conditions)_       |
### Icon conditions

The `icon` can be customized based on conditions.

| Name    | Type     | Description                                                     |
| ------- | -------- | --------------------------------------------------------------- |
| above   | any      | Use the given icon if the state or attribute above the specified value    |
| below   | any      | Use the given icon if the state or attribute below the specified value    |
| equals  | any      | Use the given icon if the value is equal to the specified value    |
| value   | any      | Compare the value of the entity with this value  |
| attribute   | string   | Use the value of this attribute to determine the above/below/equals equation  |
| entity  | string   | Use the state or given attribute value of this entity to determine the above/below/equals equation |
| styles           | object      |                             | Add custom CSS styles to the icon                   |

For example:

```yaml
- entity: sensor.node_21_humidity
  show_icon: true
  icon:
    conditions:
      - icon: mdi:car
        condition: above
        value: 20
      - icon: mdi:car-2-plus
        condition: above
        value: 30
      - icon: mdi:car-3-plus
        condition: below
        value: 50
      - icon: mdi:car-arrow-left
        condition: equals
        attribute: state
        value: 35.6      
      - icon: phu:lift-in-window-open1
        condition: above
        entity: sensor.bathroom1_window_sensor_tilt
        value: 0
      - condition: above
        value: 70
        styles:
          color: green

```