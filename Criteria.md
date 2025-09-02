# OR
The `OR` criteria is quite powerful in creating advanced conditions.<br>
Normally, when combining criteria, it means you need to meet **all** the criteria.<br>
However, utilizing the `OR` criteria, it allows you to add other criteria as its children, and only checks if you meet one of the children criteria to satisfy the parent `OR` criteria.
```yml
criteria:
  - type: OR
    children:
    - type: PERMISSION
      permission: 'some.permission'
    - type: PERMISSION
      option: 'other.permission'
```
# PERMISSION
The `permission` criteria will most likely be the most used criteria.<br>
You can define any permission for a scoreboard's criteria.
```yml
criteria:
  - type: PERMISSION
  permission: 'example.permission'
  default: true
```
The `permission` specified is the required permission the player must have to meet the criteria.<br>
`default` is optional, and defaults to `false` if not specified. If `default` is true, then the criteria will be met if even if they don't have the permission. If `default` is true, you must **negate** the permission from the player if you don't want them to meet the criteria.<br>
# EVENT
The `event` criteria is another powerful criteria.<br>
This allows you to display scoreboards when specific events are triggered!<br>
The most simple examples are the join and combat scoreboards.<br>
```yml
criteria:
  - type: EVENT
    event: 'org.bukkit.event.player.PlayerJoinEvent'
    event-player: 'getPlayer'
    stay-seconds: 6
```
`event` is the event the criteria is listening for. You must use the full package of the event. You may use any plugin's custom events as well.<br>
`event-player` is the event's method that will return the player.<br>
`stay-seconds` determines how long the scoreboard will stay up.<br>
Above is an example of a criteria listening for the PlayerJoinEvent.<br>
What happens is, the player will meet this criteria once they join the server, and it will stay up for 6 seconds.<br>

## EVENT variables
You can also use variables to get different information from the event!<br>
The syntax for an event variable is `{event.<eventName>.<method>}`.

You can call multiple methods.<br>
For example: `{event.EntityDamageByEntityEvent.getDamager.getName}`<br>
`getDamager` and `getName` are both methods.

Furthermore, if the method you input returns `null`, you can include a value to fall back to.<br>
Syntax: `{event.<eventName>.<method>:[fallback]}`<br>
Example: `{event.PlayerJoinEvent.getPlayer.getName:%player_name%}`<br>
In the example, if `getPlayer.getName` returns `null`, it will display `%player_name%` instead (which is a [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) placeholder).

The [combat scoreboard](./Default-Files#scoreboardsexample-combatyml) example showcases some variables being used.