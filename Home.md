Show multiple entity states, attributes and icons in a single card in Home Assistant's Lovelace UI

Install using [HACS](https://hacs.xyz/). Search for Room Card in the frontend list, click on download.

_OR_ Manually add [room-card.js](https://raw.githubusercontent.com/marcokreeft87/room-card/master/room-card.js)
to your `<config>/www/` folder and add the following to the `configuration.yaml` file:
```yaml
lovelace:
  resources:
    - url: /local/room-card.js
      type: module
```

To configure the card, take a look at the [configuration](https://github.com/marcokreeft87/room-card/wiki/Configuration).