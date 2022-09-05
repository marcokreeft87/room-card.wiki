This card produces an room-card and must therefore be configured as an entity in an [entities](https://www.home-assistant.io/lovelace/entities/) card.

| Name              | Type          | Default                             | Description                                      |
| ----------------- | ------------- | ----------------------------------- | ------------------------------------------------ |
| type              | string        | **Required**                        | `custom:room-card`                     |
| entity            | string        | **Required**                        | Entity ID (`domain.my_entity_id`)                |
| attribute         | string        |                                     | Show an attribute instead of the state value     |
| hide_title        | bool          | `false`                             | Hide the title                                   |
| name              | string/bool   | `friendly_name`                     | Override entity friendly name                    |
| unit              | string/bool   | `unit_of_measurement`               | Override entity unit of measurement              |
| show_icon         | bool          | `false`                             | Show the icon instead of the text based state    |
| icon              | string        | `icon`                              | Override entity icon or image                    |