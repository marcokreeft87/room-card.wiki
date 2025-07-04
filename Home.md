Show multiple entity states, attributes and icons in a single card in Home Assistant's Lovelace UI

Install by adding this repo to the custom repositories in HACS described [here](https://www.hacs.xyz/docs/faq/custom_repositories/)

_OR_ Manually add [room-card.js](https://raw.githubusercontent.com/marcokreeft87/room-card/master/room-card.js)
to your `<config>/www/` folder and add the following to the `configuration.yaml` file:
```yaml
lovelace:
  resources:
    - url: /local/room-card.js
      type: module
```

To configure the card, take a look at the [configuration](https://github.com/marcokreeft87/room-card/wiki/Configuration).