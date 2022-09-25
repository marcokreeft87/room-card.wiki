* Notification when entity isn't available
* Animations (https://github.com/marcokreeft87/room-card/discussions/50)
* Extend templates to other fields
* Template like
  ```
templates:
   - name: tap_action
     template:
       tap_action:
        action: toggle
     
  entities:
  - entity: light.lazienka_gorna_1
    name: 1
    template: tap_action
```